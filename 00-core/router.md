# Маршрутизатор запросов

Корень базы: `/Users/alancakulov/Desktop/SecondBrain`

## Как выбрать маршрут

Сначала определите тип задачи, затем — минимальный набор файлов для чтения.
Правило: не более пяти канонических файлов на одну задачу.

| Маршрут | Когда применять | Обязательные файлы | Дополнительно |
| --- | --- | --- | --- |
| `product_strategy` | стратегия продукта, аудитория, позиционирование, план | `02-canonical/products/<id>/profile.md`, `audience.md`, `plan.md` | `evidence.md`, `03-index/products.md` |
| `marketing_copy` | оффер, лендинг, реклама, продающие тексты | `02-canonical/products/<id>/offer.md`, `brand.md` | `02-canonical/owner/style.md`, `evidence.md` |
| `content` | статьи, посты, выступления, сценарии | `02-canonical/owner/style.md`, `02-canonical/products/<id>/brand.md` | `audience.md`, `06-evals/quality.md` |
| `operations` | процессы, рутины, регламенты, установка и проверка | `00-core/operating-contract.md`, `02-canonical/owner/boundaries.md`, `02-canonical/business/decisions.md` | `08-routines/daily.md`, `00-core/backup.md`, `06-evals/quality.md` |
| `architecture_change` | изменение структуры, политик, адаптеров и роутера | `00-core/operating-contract.md`, `00-core/memory-policy.md` | `06-evals/architecture-health.md`, `06-evals/quality.md` |
| `default` | всё остальное и неясные запросы | `00-core/operating-contract.md`, `00-core/memory-policy.md` | `01-inbox/README.md` |

`<id>` — это `product_id` из [`03-index/products.md`](../03-index/products.md).
Если продукт не определён, используйте `default` и зафиксируйте уточнение в
`01-inbox/`.

## Маршруты по разделам

| Тип запроса | Куда идти | Что читать первым |
| --- | --- | --- |
| Новый факт или идея | `01-inbox/` | `01-inbox/README.md` |
| Вопрос о владельце | `02-canonical/owner/` | `profile.md`, `style.md` |
| Вопрос о продукте | `02-canonical/products/` | `profile.md` продукта |
| Решения и их история | `02-canonical/business/` | `decisions.md` |
| Поиск проекта | `03-index/projects.md` | таблица проектов |
| Список продуктов | `03-index/products.md` | таблица продуктов |
| Инструменты | `04-tools/` | `04-tools/README.md` |
| Настройка агента | `05-adapters/` | `AGENTS.md` или `CLAUDE.md` |
| Проверка качества | `06-evals/` | `quality.md`, `privacy.md` |
| Проверка архитектуры | `06-evals/` | `architecture-health.md` |
| Устаревшие записи | `07-archive/` | `07-archive/README.md` |
| Ежедневная работа | `08-routines/` | `daily.md` |
| Еженедельный аудит | `08-routines/` | `weekly-audit.md` |
| Резервные копии | `00-core/` | `backup.md` |

## Алгоритм

1. Классифицируйте запрос по таблице маршрутов.
2. Откройте обязательные файлы; дополнительные — только если их не хватает.
3. Если данных нет, используйте `unknown` и `evidence_needed`, а не догадки.
4. Если подходящего раздела нет — зафиксируйте запрос в `01-inbox/`.
5. После изменения канона обновите соответствующий индекс в `03-index/`.

## Приоритет источников

1. `02-canonical/` — единственный источник истины.
2. `03-index/` — навигация и статусы.
3. `01-inbox/` — необработанные данные, доверять нельзя.
4. `07-archive/` — история, не используется как актуальный факт.
