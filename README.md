# Прогнозування продажів онлайн-ритейлера (Online Retail II)

**Команда:** Хіта Олекса, Кравчук Андрій, Шумилович Матвій

Супровідний ноутбук до проєкту з прогнозування попиту на даних
[UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)
(британський онлайн-магазин подарункових товарів, 12.2009–12.2011, ≈1 млн транзакцій).

## Структура ноутбука
1. **EDA & Preprocessing** — аномалії (дублікати, скасування, службові коди), пропуски, характеристики ряду, вибір агрегації
2. **Схема валідації** — rolling-origin backtesting (6 × 28 днів), горизонт, контроль data leakage
3. **Baselines** — наївні бенчмарки, Holt-Winters, LightGBM; метрики WAPE / MASE / Bias
4. **Місток до оптимізації** — постановка newsvendor-задачі з обмеженнями, поточні обмеження, наступні кроки

## Ключові результати (денна виручка, H = 28 днів)
| Модель | WAPE | MASE | Bias |
|---|---|---|---|
| **LightGBM (direct)** | **27.5%** | **0.86** | −8.2% |
| Holt-Winters (ETS) | 29.1% | 0.93 | −6.0% |
| Seasonal naive 364д | 32.0% | 1.01 | −6.7% |
| Seasonal naive 7д | 40.2% | 1.25 | −4.3% |
| Naive | 73.8% | 2.36 | +48.1% |

## Запуск
```bash
pip install -r requirements.txt
jupyter notebook online_retail_forecasting.ipynb
```
Дані (~45 МБ) не зберігаються в репозиторії: при першому запуску ноутбук сам завантажить їх з UCI у `data/`
і закешує в parquet. Готову версію з результатами можна переглянути у `online_retail_forecasting.html`.

Дані: Chen, D. (2012). Online Retail II [Dataset]. UCI Machine Learning Repository. CC BY 4.0.
