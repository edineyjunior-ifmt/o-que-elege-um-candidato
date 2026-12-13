# O que elege um candidato?

Projeto de ciência de dados com dados abertos do TSE (eleições gerais de 2006 a 2022), do 4º semestre de Tecnologia em Inteligência Artificial e Ciência de Dados (IFMT, Campus Várzea Grande, turma 2026.2).

**Equipe:** Ediney José da Silva Magalhães Júnior, Adriano Priebe Ciqueira, João Flávio Pompeo Silva Matos e Victor Maeda Chinen.

## Pergunta e escopo

- **Decisão e quem decide:** Com base nas eleições de 2006 a 2018, qual tipo de verba de campanha mais pesa na eleição de um candidato a deputado federal e como fica a bancada de cada partido na Câmara em 2022, para que dirigentes de partido decidam como distribuir a verba de campanha?
- **Pergunta central:** como vai ser a disposição dos partidos na Câmara dos Deputados nos próximos anos com base nas eleições anteriores?
- **Pergunta do modelo:** qual tipo de verba de campanha pesa mais na eleição de um candidato a deputado federal? O modelo aprende com as eleições de 2006 a 2018 e prevê os resultados de 2022.
- **Hipóteses exploradas na EDA:** H1 (o peso da verba muda com o espectro político do partido) e H2 (o tamanho do estado influencia essa relação).
- **Recorte do modelo:** candidaturas a deputado federal que têm receita registrada (99,3% das candidaturas de 2022, incluindo todos os eleitos).

## Dados

| Fonte | O que é | Como entra no projeto |
| :--- | :--- | :--- |
| [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/) (cdn.tse.jus.br) | Candidatos, resultado da votação, prestação de contas (receitas e despesas) e bens declarados, 2006 a 2022 | Baixado automaticamente pelo notebook (download feito em 12/10/2026) |
| Brazilian Legislative Survey (BLS), Zucco e Power (2023) | Posição ideológica estimada dos partidos (arquivo `bls9_estimates_partiespresidents_long.csv`) | Baixado manualmente (passo 3 abaixo) |

Dados da BLS: Harvard Dataverse, DOI `10.7910/DVN/6KVTUV`.

## Como rodar do zero

Pré-requisitos: uma conta Google (o notebook roda no Google Colab e grava os arquivos no Google Drive de quem executa).

**Espaço necessário:** cerca de 4,3 GB no Google Drive (arquivos baixados do TSE, arquivos em Parquet e a base final).

1. Abra o notebook `PPI_4semestre_pipeline_projeto_eleicoes_tse.ipynb` no [Google Colab](https://colab.research.google.com) (Arquivo → Fazer upload do notebook, ou Abrir do GitHub).
2. Execute a **primeira célula**. Ela conecta o Drive (autorize o acesso) e cria a pasta `MyDrive/projeto_eleicoes_tse` com as subpastas do projeto.
3. **Baixe o arquivo da BLS** `bls9_estimates_partiespresidents_long.csv` no Dataverse (DOI acima) e coloque-o em `MyDrive/projeto_eleicoes_tse/raw/externos/` (crie a pasta `externos` se ela não existir).
4. Execute o restante do notebook: **Ambiente de execução → Executar tudo**. Na primeira execução o notebook baixa os arquivos do TSE para o Drive; arquivos que já existem são reaproveitados.
5. Se alguma célula reclamar de pacote ausente (por exemplo `duckdb`), rode `!pip install duckdb` em uma célula nova e execute de novo.

O `random_state=42` está fixado no modelo (Random Forest) e a divisão treino/teste é por ano, sem sorteio, então os resultados devem sair idênticos.

### O que conferir ao final

| Conferência | Valor esperado |
| :--- | :--- |
| Candidaturas de deputado federal na base de análise | 34.058 (treino 24.088 e teste 9.970, antes do recorte por receita) |
| Base de análise (`base_analitica.csv`) | 122.438 linhas e 32 colunas |
| Candidaturas de 2022 em `previsoes.csv` | 9.900, com 513 eleitos |
| Precisão média da Random Forest no teste (2022) | 0,564 (baseline: 0,052) |
| Precisão nos 513 primeiros / ROC-AUC | 0,561 / 0,966 |
| Previstos eleitos que de fato foram eleitos (ranking por estado) | 292 de 513 |


### Estrutura de pastas criada no Drive

```
projeto_eleicoes_tse/
├── raw/
│   ├── tse_dados_abertos/   # arquivos zip baixados do TSE
│   └── externos/            # arquivo da BLS (passo 3)
├── raw_parquet/             # camada bruta convertida para Parquet
├── dataset/
│   ├── candidaturas_analise.parquet   # base de análise (uma linha por candidatura)
│   ├── base_analitica.csv             # mesma base de análise, em CSV
│   ├── previsoes.csv                  # previsões do modelo para 2022, com posição no estado e previsto eleito
│   └── importancia_verbas.csv         # peso de cada tipo de verba, por ano (alimenta a tela)
└── logs/
```

## Método

1. **Pipeline (ELT):** download dos zips do TSE, conversão para Parquet e transformação com SQL no DuckDB, gerando `candidaturas_analise.parquet` e `base_analitica.csv`.
2. **EDA:** variável-alvo (`eleito`), dicionário de dados, hipóteses H1 e H2, composição da Câmara por espectro e análise de dados ausentes.
3. **Divisão temporal:** treino com as eleições de 2006 a 2018 e teste com 2022, feita antes de qualquer ajuste; o teste é usado uma única vez.
4. **Variáveis:** seis tipos de verba (pessoa física, pessoa jurídica, partido, outros candidatos, própria, outras) em múltiplos da receita mediana de cada ano, mais patrimônio e perfil do candidato. O preenchimento de nulos, a codificação das categorias e o modelo ficam dentro de um `Pipeline` do scikit-learn; o recorte e a conversão pela mediana do ano são feitos antes, sem usar o resultado.
5. **Modelos:** regressão logística, Random Forest e Gradient Boosting, comparados por validação cruzada deixando um ano do treino de fora por vez; vence a Random Forest.
6. **Peso de cada tipo de verba:** importância por permutação, com e sem a despesa.
7. **Decisão v0:** em cada estado, as candidaturas com maior probabilidade, até o número de vagas, são as previstas eleitas; somando por partido, obtém-se a bancada prevista.

## Resultados principais

- **O tipo de verba que mais pesa depende do regime de financiamento.** Doações de empresas pesaram mais em 2006 e 2010 (0,179 e 0,140), perderam peso em 2014 (0,052) e valem zero em 2018 e 2022, porque deixaram de existir. A verba do partido ganha peso a cada eleição (0,011 em 2006, 0,135 em 2018); a de pessoa física é estável (0,045 a 0,071). Verba própria, de outros candidatos e outras pesam pouco.
- **Desempenho em 2022:** precisão média de 0,564 contra 0,052 do baseline, cerca de 11 vezes mais.
- **Bancada prevista:** 82% das cadeiras ficaram no partido certo (92 de 513 no partido errado), mas o modelo subestimou o PL (48 previstas contra 98) e o PT (51 contra 69).

## Tela em Power BI

O arquivo `tela_o_que_elege_um_candidato.pbix`, na raiz do repositório, abre no Power BI Desktop e usa os arquivos `previsoes.csv` e `importancia_verbas.csv` gerados pelo notebook. A tela tem um filtro por estado, quatro indicadores (candidaturas, acerto no topo do ranking, precisão média e cadeiras no partido certo), o ranking das 15 candidaturas com maior chance de eleição, a bancada prevista e real dos 12 maiores partidos e o peso de cada tipo de verba por eleição.

## Limitações

- Mudança de regime do financiamento (fim das doações de empresas e fundo partidário) entre treino e teste.
- Verba e eleição se influenciam nos dois sentidos: a importância mostra o que o modelo usa, não o efeito de dar dinheiro a alguém.
- O modelo usa a verba final da campanha, conhecida só ao fim dela; é uma demonstração depois do fato.
- O modelo avalia cada candidatura isoladamente e não vê a força do partido como um todo, o que explica parte dos erros na bancada.
- A classificação ideológica depende do corte (±0,30) e das ondas da pesquisa BLS; o UNIÃO foi classificado manualmente como Centro.
- O resultado vale para candidatos que prestaram contas de campanha.
