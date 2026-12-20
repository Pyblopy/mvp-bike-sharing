# MVP – Análise Exploratória e Pré-processamento: demanda diária de bicicletas compartilhadas

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pyblopy/mvp-bike-sharing/blob/main/MVP_Bike_Sharing.ipynb)

Análise exploratória e preparação dos dados diários do sistema **Capital Bikeshare** (Washington D.C., 2011–2012), com vistas a um uso preditivo futuro do tipo **regressão** (alvo: `cnt`, total de aluguéis por dia). O trabalho termina na preparação dos dados: nenhum modelo é treinado.

## Perguntas investigadas

| | Hipótese | Resultado |
|---|---|---|
| H1 | A demanda cresce com a temperatura, mas não de forma monotônica | Sustentada: máximo perto de 24–28 °C e queda acima de 28 °C, nos dois anos |
| H2 | Chuva/neve leve reduz a demanda mesmo dentro da mesma estação | Sustentada, com amostra pequena (21 dias de chuva) |
| H3 | Total parecido entre dias úteis e não úteis, com composição diferente | Sustentada: 13% × 32% de usuários casuais |

## Estrutura do repositório

```
.
├── MVP_Bike_Sharing.ipynb   # relatório completo (código, resultados, interpretações, decisões)
├── data/
│   └── day.csv              # cópia do arquivo original da UCI (731 linhas, sem alterações)
├── requirements.txt         # dependências e versões testadas
└── README.md
```

## Como executar

1. Clique no botão **Abrir no Colab** acima, ou abra `MVP_Bike_Sharing.ipynb` no Google Colab.
2. Use *Ambiente de execução → Executar tudo*.

Não é preciso enviar arquivos nem usar credenciais. O notebook lê `data/day.csv` pela URL *raw* deste repositório. Se o GitHub estiver indisponível, usa o pacote oficial da UCI. Nos dois casos, a integridade do arquivo é conferida por hash SHA-256. Todas as bibliotecas já vêm instaladas no Colab (ver `requirements.txt`). Não há etapas aleatórias, e a semente fica fixada em 42 por precaução.

## Dados

- **Fonte:** Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
- **Página:** https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
- **Arquivo usado:** `day.csv` (um registro por dia, de 01/01/2011 a 31/12/2012), obtido em 19/12/2026
- **Licença:** CC BY 4.0. A base pede a citação de Fanaee-T & Gama, *Progress in Artificial Intelligence* (2014), doi:10.1007/s13748-013-0040-3
- **Dados pessoais:** não há; a base contém apenas contagens agregadas por dia

## Principais decisões de pré-processamento

| | Decisão | Motivo |
|---|---|---|
| D1 | Umidade = 0% em 10/03/2011 tratada como ausente e imputada pela mediana dos dias chuvosos do treino | Comparação de três regras de imputação por MAE: a regra escolhida errou 3,8 p.p. nos dias de chuva, contra 15,7 p.p. da interpolação temporal |
| D2 | Remoção de `atemp` (sensação térmica) | Correlação de 0,99 com `temp` e um registro incompatível (12 °C de sensação com 30 °C de temperatura) |
| D3 | Valores extremos mantidos, inclusive o furacão Sandy (29/10/2012) | São valores reais. Remover pelo IQR descartaria 57 dias, 84% deles fins de semana/feriados |
| D4 | Exclusão de `casual`/`registered` e divisão cronológica (treino até 30/06/2012) | `casual + registered = cnt` (vazamento) e série com tendência de +58% ao ano |
| D5 | One-hot nas categóricas e padronização nas contínuas, ajustados só no treino | Códigos inteiros não são quantidades. O ajuste só no treino evita vazamento |

## Autoria e créditos

Trabalho desenvolvido como MVP da disciplina de Análise de Dados e Boas Práticas. Base de dados de Hadi Fanaee-T (UCI). Elaborado com apoio de assistente de IA (Claude, Anthropic); as saídas e as conclusões foram verificadas a partir da execução do notebook.
