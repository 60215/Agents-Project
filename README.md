# Агент поддержки магазина онлайн-курсов

Видео доступно по ссылке: https://disk.360.yandex.ru/d/XNKVfjgeRShvzQ

ИИ-агент на базе **PydanticAI** и **SQLite** (rag/безопасность/лимиты/hitl/skills/traces). 

## 1. Установка и настройка

Прораннено на python 3.12

```bash
pip install -U "pydantic>=2.11" pydantic-ai python-dotenv model2vec numpy
```

Создайте `.env` в корне репозитория(.env.example для референса):

```env
LLM_MODEL=your-model-name
LLM_BASE_URL=https://api.example.com/v1
LLM_API_KEY=your-api-key
```

## 2. Запуск агента

Откройте `notebook.ipynb` и выполните ячейки сверху вниз до раздела **TOOLing** включительно — база `shop.db` соберётся автоматически из `data/shop.sql`, а индекс RAG загрузится из `data/rules.md` и `data/courses.md`.

Пример вызова агента в ячейке:

```python
db = new_shop_db()
res = await agent_v2.run(
    "Мой email boris.kovalev@example.com. Какие у меня есть заказы?",
    deps=ShopDeps(db, strict=True),
    usage_limits=LIMITS,
)
print(res.output)
```

* **HITL-режим**: выполните раздел **Human In The Loop** (`agent_v2_human_loop` с `confirm=ask_human`) — перед возвратом агент запросит подтверждение `[y/n]`.
* **Трейсинг**: используйте `await run_with_trace(agent_v2, q, trace_name="...", deps=..., usage_limits=LIMITS)` и просмотр через `show_trace(Path("traces/<имя>.json"))`.

## 3. Запуск Eval

В `notebook.ipynb` выполните все ячейки до, и разделы помеченные как **EVAL ...**, много разных конфигов, но v1 самый базовый(просто лимиты), а v2 проходит весь эвал:

```python
res_v2 = await run_eval(agent_v2, strict=True, version="v2", runs=3)
summarize(res_v1_sres_v2ecu_pm, "v2 (фичи)")
print("\nОшибки v2:")
for r in res_v1_secu_pm:
    if not r["ok"]:
        print(f"  ❌ {r['name']}: {r['ans'][:120]!r}")
```

* Трейсы прогонов автоматически сохраняются в папку `traces/`.