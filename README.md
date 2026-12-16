# AI Advertising Optimizer

Оптимізація рекламних рішень за обмеженого бюджету: симулятор аукціону другої ціни, 10 стратегій ставок (від випадкової до uplift-моделі з контролем темпу витрат і обмеженням окупності) і перевірка на реальних даних Criteo Uplift та iPinYou.

Увесь код і результати — в одному ноутбуці `AI_Advertising_Optimizer.ipynb`. Він уже виконаний: графіки й таблиці видно без запуску.

## Структура

```
ad_optimizer/
├── AI_Advertising_Optimizer.ipynb   # код, результати, висновки (13 розділів)
├── requirements.txt                 # версії пакетів
├── README.md
└── data/                            # не входить до репозиторію, див. «Дані»
    ├── criteo-research-uplift-v2.1.csv.gz
    └── ipinyou/
        ├── files.md5
        └── training2nd/{imp,clk,conv}.2013060[6-9].txt.bz2, …1[0-2].txt.bz2
```

| Розділи ноутбука | Що потрібно |
|---|---|
| 1–7: симулятор, стратегії, стійкість, обчислення | лише пакети |
| 8, 11.1: реальні дані Criteo | файл Criteo |
| 9, 11.2, 12: світ «criteo», контекстний bandit, ROI | лише пакети |
| 10: ціни аукціонів iPinYou | логи iPinYou |

## Встановлення

Потрібен Python 3.11 або новіший (перевірено на 3.13.1).

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Дані

**Criteo Uplift v2.1** — 311 МБ, 13 979 592 рядки. Ліцензія CC BY-NC-SA 4.0, лише некомерційне використання.

1. Завантажте `criteo-research-uplift-v2.1.csv.gz` зі сторінки https://huggingface.co/datasets/criteo/criteo-uplift.
2. Покладіть його в `data/`.
3. Перевірте контрольну суму SHA-256: `2716e1bf0fd157a93b5bf86924d9088419dfbac2022c6cd90030220634f616dc`.

```powershell
(Get-FileHash data\criteo-research-uplift-v2.1.csv.gz -Algorithm SHA256).Hash
```

**iPinYou, сезон 2** — 759 МБ. Офіційні сервери недоступні, тому використано копію на Figshare: https://figshare.com/articles/dataset/ipinyou_contest_dataset_season2/5732328.

1. Завантажте 21 файл `imp.*`, `clk.*`, `conv.*` за 6–12 червня 2013 року і покладіть їх у `data/ipinyou/training2nd/`.
2. Завантажте `files.md5` у `data/ipinyou/`.
3. Звірте контрольні суми MD5 з `files.md5`: копію виклав сторонній користувач.

Перший запуск розділу 10 збирає з логів таблицю `data/ipinyou/imp_season2.parquet` (≈10 хвилин, 228 МБ); далі вона береться з кешу.

## Запуск

Повний запуск, ≈40 хвилин. Числа збігаються з висновками в розділі 13:

```powershell
jupyter nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=6000 AI_Advertising_Optimizer.ipynb
```

Швидка перевірка, що все працює. Займає ≈10 хвилин (якщо кеш iPinYou уже зібрано): 3 запуски замість 10, чверть даних Criteo, менша вибірка для моделі iPinYou. Числа відрізнятимуться від висновків:

```powershell
$env:AD_OPT_QUICK = "1"; jupyter nbconvert --to notebook --execute --output quick_run.ipynb AI_Advertising_Optimizer.ipynb; Remove-Item Env:AD_OPT_QUICK
```

Можна також відкрити ноутбук у Jupyter (`jupyter notebook`) і виконати клітинки по черзі.

## Відтворюваність

- Усі стратегії в одному сценарії бачать ті самі «світи»: однакових користувачів, ціни й випадкові числа (seed 0–9).
- Параметри середовища й контролю темпу підбиралися на інших seed (100, 200–202), щоб не підганяти їх під тестові.
- Час рішення й пам'ять залежать від комп'ютера; решта чисел відтворюється точно.

## Головний результат

У синтетичному світі uplift + контроль темпу витрат набирає 93 % доходу оптимальної стратегії проти 65 % у найкращого суперника. На реальних даних Criteo вибір користувачів за uplift лише зрівнюється зі звичайним автобідером «під покупки». Зате з ціллю окупності тільки uplift-оцінка дає змогу цю ціль справді дотримати: стратегії, що рахують приписані покупки, переоцінюють свою окупність у 3–9 разів.
