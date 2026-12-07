# Séries temporais: temperatura mensal de três fazendas

Previsão da temperatura média mensal de três fazendas, escolhendo o modelo certo para o comportamento de cada série: com ou sem tendência, com ou sem ciclo anual.

🔗 **Página do projeto no portfólio:** [amandinha-gomes.github.io/projetos/series.html](https://amandinha-gomes.github.io/projetos/series.html)

---

## Os dados

Uma série de temperatura média mensal por fazenda. A da Fazenda 1, por exemplo, tem 732 meses, de maio de 1963 a abril de 2024.

| Fazenda | Comportamento |
|---|---|
| Fazenda 1 | Estacionária |
| Fazenda 2 | Estacionária |
| Fazenda 3 | Não estacionária (com tendência), estacionária após uma diferenciação, com sazonalidade anual |

## O que foi feito

1. **Preparação:** data transformada em índice temporal e visualização de cada série.
2. **Modelo ingênuo** como referência, usando o operador `shift`.
3. **Estacionariedade:** testes ADF e KPSS, e diferenciação na Fazenda 3.
4. **Sazonalidade:** decomposição da série e leitura das funções ACF e PACF.
5. **Modelagem:** AR, ARMA, ARIMA e SARIMA, com parâmetros escolhidos pelo AIC e busca em grade (grid search).
6. **Avaliação:** real × previsto, MAE, MSE, RMSE, análise dos resíduos e previsão dos 12 meses seguintes.

## Resultados

| Fazenda | Modelo | MAE | MSE | RMSE |
|---|---|---|---|---|
| Fazenda 1 | AR(14), ordem lida na PACF | 1,0427 | 1,8489 | 1,3597 |
| Fazenda 1 | **AR(25), ordem escolhida pelo AIC** | 0,9200 | 1,5935 | **1,2623** |
| Fazenda 2 | AR(10) | 1,3003 | 2,6778 | 1,6364 |
| Fazenda 2 | **ARMA(24,2), grid search pelo AIC** | 1,0656 | 1,9805 | **1,4073** |
| Fazenda 3 | ARIMA(1,1,1) | 3,1113 | 12,2917 | 3,5060 |
| Fazenda 3 | **SARIMA(1,1,1)(1,1,1,12)** | 0,5905 | 0,7208 | **0,8490** |

Na Fazenda 3, trocar o ARIMA pelo SARIMA reduziu o erro em **76%**. A diferenciação tira a tendência, e a parte sazonal com período 12 captura o ciclo anual da temperatura, comparando cada mês com o mesmo mês do ano anterior.

## Ferramentas

Python · pandas · statsmodels · Matplotlib · Google Colab

## Estrutura do repositório

```
├── Projeto_Fazendas_Completo.ipynb            # desafio final: as três fazendas
├── Diferenciacoes_Series_Temporais.ipynb      # atividade preparatória (Fazenda 3)
├── dados/
│   ├── Temperatura_mensal_F1.csv
│   ├── Temperatura_mensal_F2.csv
│   └── Temperatura_mensal_F3.csv
└── README.md
```

## Equipe

Amanda Ferreira Gomes, Antônio Carlos e Isabelli Luz · UniSENAI.# series-temporais-temperatura
Comparação de modelos AR, ARMA e SARIMA para prever a temperatura média mensal de três fazendas.
