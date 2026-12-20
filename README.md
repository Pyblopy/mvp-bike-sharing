# MVP: demanda diária de bicicletas compartilhadas (Washington D.C., 2011–2012)

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Pyblopy/mvp-bike-sharing/blob/main/MVP_Bike_Sharing.ipynb)

Análise exploratória e pré-processamento dos dados diários do Capital Bikeshare. O alvo pensado para um uso preditivo futuro é `cnt`, o total de aluguéis por dia, o que caracteriza uma regressão. Nenhum modelo é treinado neste trabalho.

## Hipóteses

| | Hipótese | Resultado |
|---|---|---|
| H1 | A demanda sobe com a temperatura, mas não de forma monotônica | Sustentada: a mediana cresce até 24–28 °C e cai acima de 28 °C, nos dois anos |
| H2 | Chuva ou neve leve reduz a demanda dentro da mesma estação | Sustentada, com poucos dados: 21 dias de chuva |
| H3 | O total é parecido entre dias úteis e não úteis, mas a composição muda | Sustentada: usuários casuais são 13% dos aluguéis em dias úteis e 32% nos demais |

## Estrutura do repositório

```
.
├── MVP_Bike_Sharing.ipynb   notebook com código, resultados, interpretações e decisões
├── data/
│   └── day.csv              arquivo original da UCI (731 linhas, sem alterações)
├── requirements.txt         dependências e versões testadas
└── README.md
```

## Como executar

1. Clique no botão "Abrir no Colab" acima.
2. Use *Ambiente de execução → Executar tudo*.

Não é preciso enviar arquivos nem informar credenciais. O notebook lê `data/day.csv` pela URL raw deste repositório e confere o hash SHA-256 do arquivo. Se o GitHub estiver indisponível, ele usa o pacote oficial da UCI, com a mesma verificação. As bibliotecas já vêm instaladas no Colab. Não há etapas aleatórias; a semente é fixada em 42 por precaução.

## Dados

- **Fonte:** Fanaee-T, H. (2013). *Bike Sharing* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5W894
- **Página:** https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
- **Arquivo usado:** `day.csv`, um registro por dia, de 01/01/2011 a 31/12/2012. Obtido em 19/12/2026.
- **Licença:** CC BY 4.0. O `Readme.txt` pede a citação de Fanaee-T & Gama, *Progress in Artificial Intelligence* (2013), pp. 1–15, doi:10.1007/s13748-013-0040-3.
- **Dados pessoais:** não há. A base traz apenas contagens agregadas por dia.

## Decisões de pré-processamento

| | Decisão | Motivo |
|---|---|---|
| D1 | Umidade igual a 0% em 10/03/2011 tratada como ausente e imputada pela mediana dos dias chuvosos do treino | Entre três regras de imputação, a escolhida teve erro médio de 3,8 p.p. nos dias de chuva, contra 15,7 p.p. da interpolação temporal |
| D2 | Remoção de `atemp` (sensação térmica) | Correlação de 0,99 com `temp`, e um registro incompatível em 17/08/2012 |
| D3 | Valores extremos mantidos, inclusive o dia 29/10/2012 | São valores reais. Remover pelo IQR tiraria 57 dias, 84% deles fins de semana ou feriados |
| D4 | Exclusão de `casual` e `registered` e divisão cronológica (treino até 30/06/2012) | `casual + registered = cnt`, o que causaria vazamento. A série tem tendência de crescimento |
| D5 | One-hot nas categóricas e padronização nas contínuas, ajustadas só no treino | Códigos inteiros não são quantidades. Ajustar só no treino evita vazamento |

## Autoria

Base de dados de Hadi Fanaee-T (UCI). Utilizei o Claude (Anthropic) para escrever uma primeira versão de parte dos textos e para revisar o código. Reescrevi as interpretações, as decisões e as conclusões, e confiro os resultados no notebook. Sou responsável pelo código e pelo conteúdo deste trabalho.
