# Аудит модуля стрес-тестування (Version 8) і план реалізації

## 1. Висновок
Стрес-тестування зараз — лише форма параметрів і статичні демо-графіки. Жодного HTTP-запиту не надсилається, і в Python Backend немає жодного розрахунку Монте-Карло, VaR/CVaR чи стрес-сценаріїв. Backend сам це декларує як «not implemented». Для справжнього стрес-тесту потрібен новий сервіс, новий endpoint і підключення frontend. Перевірено читанням коду; тести й запити в цьому аудиті не запускались.

## 2. Чому інтерфейс лише демонстраційний (перевірено)
- `src/features/scenarios/stress-test-panel.tsx:59-63` — `apply()` лише валідує форму і робить `setSaved(form)`. Немає ні `client`, ні `fetch`, ні `useBackendStatus`.
- `stress-test-panel.tsx:141-148` — кнопка «Застосувати параметри демо-перегляду» і статичний текст повідомлення. Воно показується завжди, незалежно від стану backend.
- `stress-test-panel.tsx:37-47` — `validateStressSettings` перевіряє лише horizon і seed. `simulations`, `confidence` і `taxRate` нікуди не передаються.
- `src/features/scenarios/scenario-charts.tsx:23` — віяловий графік, розподіл і VaR/CVaR беруть дані з `demoFan`, `demoDistribution` і `demoRiskMarkers` у `src/lib/demo-fixtures.ts:75-120`. На рядку 135 прямо написано «Статичні демонстраційні значення».
- `src/lib/api/client.ts` має лише `health` і `runBacktest`; методу для стрес-тесту немає.

## 3. Стан backend (перевірено)
Endpoint-и в `backend/app/api/v1/routes.py`: `/health`, `/system/status`, `/assets`, `/assets/{symbol}`, `/market-data/history`, `/exchange-rates/history`, `/portfolio/backtest`. Endpoint-а для сценаріїв немає.
- `backend/app/services/system_status.py:14-20` — `monte_carlo`, `risk` (VaR/CVaR) і `stress_scenarios` позначені як нереалізовані.
- `backend/app/schemas/health.py:13`, `backend/app/main.py:25` — «No tax, Monte Carlo or risk metrics yet».
- `backend/app/policy.py:22-30` — є лише константи: confidence 0.95, horizon 252, 1000 simulations, `correlation_method="cholesky"`, `exchange_rate_as_correlated_factor=True`. Код, який їх використовує, відсутній.

| Можливість | Статус |
|---|---|
| Історичні кризові періоди | Частково: їх можна отримати через бектест за обраний період, але готових сценаріїв немає |
| Гіпотетичні шоки, шоки окремих активів, корельовані шоки | Не реалізовано |
| Монте-Карло, симуляції на основі волатильності | Не реалізовано (є лише параметри в policy) |
| Максимальне просідання і відновлення | Реалізовано й протестовано: `domain/risk.py:54-72`, `tests/test_risk.py` |
| Волатильність, Sharpe, Sortino | Реалізовано й протестовано: `domain/risk.py:75-116` |
| Розподіл збитків, VaR, CVaR | Не реалізовано |
| Валютні сценарії USD/UAH | Не реалізовано; курс НБУ використовується лише в бектесті |

## 4. Що можна використати повторно
- `services/market_data.py` і `providers/yahoo.py`, `nbu.py` — валідовані історичні ціни та курс НБУ.
- `services/alignment.py:66` (`align`) — вирівнювання за сесіями XNYS без заглядання в майбутнє.
- `domain/portfolio_engine.py` — конвертація UAH→USD (`convert_uah_to_usd`, рядок 45) і модель щомісячного ребалансування.
- `services/backtest.py:53` (`validate_configuration`) — перевірка ваг і активів.
- `domain/risk.py` (`max_drawdown`, `drawdown_series`) — для траєкторій сценаріїв.
- `core/errors.py` — формат помилок; `schemas/portfolio.py` (`AllocationIn`, `DataSource`, `BacktestWarning`).

## 5. Оцінка методології
- Монте-Карло має бути корельованим: багатовимірні щоденні лог-доходності активів в USD плюс зміна курсу USD/UAH як окремий корельований фактор. Це факторизація Холецького за історичним вікном, як і задано в policy. Незалежні випадкові зміни занизили б хвостовий ризик.
- Варіанти: параметричний (нормальний) розподіл або історичний bootstrap блоками. Bootstrap краще зберігає «товсті хвости» (особливо для BTC-USD і стрибків курсу гривні), але потребує достатньої історії. Пропоную нормальну модель за Холецьким як версію 1.0 і явно описати її обмеження.
- VaR/CVaR рахуються від розподілу кінцевої вартості в UAH і в USD відносно початкового капіталу, на рівні довіри з форми.
- Податок: модель податку в backend не реалізована (`tax` у списку not_implemented). Слайдер ставки або не передається на першому етапі, або потребує окремого рішення.
- Три типи результатів позначаються окремо: «історичний», «гіпотетичний шок», «симуляція». Симуляція ніколи не подається як ринкові дані.
- Обмеження: стаціонарність оцінок за історичним вікном, нормальність, можлива нестача історії (BTC-USD, вихідні дні для криптовалюти й курсу), режимні зміни курсу НБУ.

## 6. Рекомендована архітектура (мінімальна)
```text
StressTestPanel ──POST /api/v1/portfolio/stress-test──▶ routes.py (тільки HTTP)
                                                         └─▶ services/stress_test.py
                                                               ├─ market_data + alignment (історичне вікно)
                                                               ├─ domain/monte_carlo.py (Холецький, seed)
                                                               ├─ domain/shocks.py (миттєві шоки)
                                                               └─ domain/tail_risk.py (VaR, CVaR, перцентилі)
```
- **Запит:** allocations, initial_capital_uah, estimation_start/end, simulations (≤ ліміт), horizon_sessions, confidence, seed, необов'язкові shocks `{symbol|USDUAH: pct}`.
- **Відповідь:** metadata (methodology `stress-1.0`, оцінене вікно, seed), percentile_paths (p5/p25/p50/p75/p95, USD і UAH), final_distribution (гістограма), var/cvar (USD, UAH), shock_result, warnings, data_sources.
- **Frontend:** `lib/api/stress-schema.ts` для валідації відповіді під час виконання; метод `runStressTest` у `client.ts`; панель і графіки в `features/scenarios` показують реальний результат, а демо — лише з позначкою DEMO і без підміни.

## 7. Файли для змін
- Нові файли: `backend/app/domain/monte_carlo.py`, `tail_risk.py`, `shocks.py`, `backend/app/services/stress_test.py`, `backend/app/schemas/stress.py`, `backend/tests/test_monte_carlo.py`, `test_tail_risk.py`, `test_stress_api.py`, `src/lib/api/stress-schema.ts`, тест схеми.
- Змінити: `api/v1/routes.py` (новий маршрут), `api/deps.py`, `policy.py` (версія методології, ліміти, вікно), `services/system_status.py` (переведення пунктів у реалізовані), `schemas/health.py` і `main.py` (опис), `src/lib/api/client.ts`, `stress-test-panel.tsx`, `scenario-charts.tsx`, документація.
- Не змінювати: `services/backtest.py`, `domain/portfolio_engine.py`, `domain/risk.py`, `features/backtest`.

## 8. Ризики
- Час розрахунку на Render free tier: 1000×252×(N+1) — швидко в NumPy, але отримання даних і «холодний» старт можуть перевищити тайм-аут. Потрібен верхній ліміт кількості симуляцій.
- Старі розгортання backend не мають нового маршруту; frontend має показувати зрозумілу помилку, а не демо.
- Нестача історії для активу призводить до помилки або попередження, а не до заповнення пропусків.
- Ставка податку з форми не має моделі в backend.

## 9. Тести
- Монте-Карло: відтворюваність за seed; вибіркова кореляція ≈ цільовій; середнє і волатильність збігаються з вхідними в межах допуску.
- VaR/CVaR: точні значення на відомому малому розподілі; CVaR ≥ VaR.
- Шоки: −20% на актив із вагою 50% дає −10% у USD; шок курсу змінює лише UAH-вартість.
- Валюта: UAH = USD × симульований курс.
- API: валідація (ваги, ліміти), формат помилок, мок провайдерів.
- Frontend: тест схеми відповіді; браузерна перевірка, що натискання кнопки надсилає реальний POST.

## 10. Поетапний план (кожен етап — лише за вашою командою)
1. Backend-домен: `tail_risk.py` і `monte_carlo.py` з юніт-тестами.
2. Сервіс, схеми й endpoint `/portfolio/stress-test` з тестами API; оновлення `system_status`.
3. Гіпотетичні шоки (активи + USD/UAH).
4. Frontend: схема, клієнт, підключення панелі та графіків, прибирання демо-тексту для реального шляху.
5. Розгортання на Render і перевірка одного реального запиту.

## Потрібно уточнити
- Чи враховувати податок 23% на цьому етапі, чи прибрати слайдер до появи моделі податку.
- Яке історичне вікно оцінки використовувати за замовчуванням (наприклад, останні 5 років).
- Чи потрібні готові кризові сценарії (2008, 2020, 2022, девальвація 2014-2015), чи лише Монте-Карло й ручні шоки.
