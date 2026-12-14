# Detecção de Fraude em Transações de Cartão de Crédito

Projeto desenvolvido no desafio da DIO, com dados reais de transações de cartão de crédito.

## O problema
Apenas 0,17% das transações são fraude. Com esse desbalanceamento, um modelo que responde "não é fraude" para tudo acerta 99,8% das vezes e não serve para nada. Por isso a avaliação usa recall, precision e F1 da classe de fraude, e não acurácia. Recall mede quantas fraudes reais foram encontradas, precision mede quantas das marcadas eram mesmo fraude, e o F1 equilibra as duas.

## Preparação dos dados
- Carga do dataset pelo link, com pandas
- Log do valor com np.log1p e padronização com StandardScaler
- Separação treino/teste com stratify, mantendo a proporção de fraudes
- Balanceamento aplicado apenas no treino, para não vazar o teste

## Comparação dos modelos (classe de fraude)
| Modelo | Precision | Recall | F1 |
|---|---|---|---|
| Regressão Logística | 0,83 | 0,68 | 0,75 |
| Random Forest balanceado | 0,96 | 0,74 | 0,84 |
| XGBoost | 0,87 | 0,83 | 0,85 |
| Random Forest + GridSearchCV | 0,80 | 0,84 | 0,82 |

A curva ROC da Regressão Logística teve AUC 0,949 e a curva Precision-Recall, AP 0,739.

## Limiar de decisão e SHAP
Baixar o limiar de 0,5 para 0,3 elevou o recall para 0,92, mas derrubou a precision para 0,03, com 3.342 alarmes falsos. O limiar escolhido foi 0,5, pelo equilíbrio. A variável mais importante foi V14, seguida de V10, V12, V4 e V17. O SHAP mostrou que o padrão das variáveis transformadas por PCA pesa mais que o valor da transação.

## O que mudei em relação à Expert
- Identifiquei e corrigi o vazamento de dados ao aplicar SMOTE na base inteira, que gerava métricas perfeitas e falsas
- Comparei undersampling, oversampling e class_weight="balanced"
- Usei GridSearchCV escolhendo pelo recall, chegando a max_depth=10 e min_samples_leaf=5

## Como executar
Abra o notebook `deteccao-fraude-cartao-credito.ipynb` e execute todas as células. O dataset é lido pelo link, sem download.
