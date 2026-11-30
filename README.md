# Second Brain

Персональная база знаний в Markdown-файлах. Работает с любым AI-агентом,
который умеет читать и писать файлы: Codex, Claude и другие. Память не привязана
к конкретному инструменту.

Корень системы: `/Users/alancakulov/Desktop/SecondBrain`

## Структура

| Каталог | Назначение |
| --- | --- |
| `00-core/` | контракт работы, политика памяти, маршрутизатор, резервное копирование |
| `01-inbox/` | быстрая фиксация мыслей, ссылок и наблюдений |
| `02-canonical/` | проверенные знания: владелец, продукты и журнал решений |
| `03-index/` | реестры продуктов и проектов |
| `04-tools/` | описания инструментов и скриптов |
| `05-adapters/` | адаптеры `AGENTS.md` и `CLAUDE.md` к одной памяти |
| `06-evals/` | проверки качества и приватности |
| `07-archive/` | устаревшие записи с историей |
| `08-routines/` | ежедневная рутина и недельный аудит |

## С чего начать

1. Прочитайте [`00-core/operating-contract.md`](00-core/operating-contract.md).
2. Заполните профиль владельца в [`02-canonical/owner/profile.md`](02-canonical/owner/profile.md).
3. Замените `p_example` на реальный продукт: папка
   `02-canonical/products/p_example/`, затем строки в
   [`03-index/products.md`](03-index/products.md) и
   [`03-index/projects.md`](03-index/projects.md).
4. Заполните файлы продукта: [`audience.md`](02-canonical/products/p_example/audience.md),
   [`offer.md`](02-canonical/products/p_example/offer.md),
   [`evidence.md`](02-canonical/products/p_example/evidence.md),
   [`brand.md`](02-canonical/products/p_example/brand.md),
   [`plan.md`](02-canonical/products/p_example/plan.md).
5. Настройте резервное копирование по [`00-core/backup.md`](00-core/backup.md).
6. Выполните одну реальную задачу и сохраните первую коррекцию в `01-inbox/`.
7. Ведите журнал решений в
   [`02-canonical/business/decisions.md`](02-canonical/business/decisions.md).

Все незаполненные места помечены `<заполнить>`, `unknown` или `evidence_needed`.
Это не ошибки: так система отличает факт от гипотезы.

## Как работают агенты

Агент читает адаптер ([`05-adapters/AGENTS.md`](05-adapters/AGENTS.md) или
[`05-adapters/CLAUDE.md`](05-adapters/CLAUDE.md)), затем
[`00-core/router.md`](00-core/router.md) и не более пяти канонических файлов по
маршруту задачи. Канон меняется только после согласования, новые факты сначала
попадают в `01-inbox/`.

## Установщик

Скрипт `install_second_brain.py` должен лежать рядом с папкой-шаблоном
`SecondBrain/`: установщик ищет шаблон по пути `<папка скрипта>/SecondBrain`.

```bash
python3 install_second_brain.py install --target ./MySecondBrain \
  --product-id p_my_product --product-name "Мой продукт"

python3 install_second_brain.py install --target ./MySecondBrain \
  --product-id p_my_product --product-name "Мой продукт" --dry-run

python3 install_second_brain.py add-product --target ./MySecondBrain \
  --product-id p_second --product-name "Второй продукт"

python3 install_second_brain.py check --target ./MySecondBrain

python3 install_second_brain.py rollback \
  --manifest ./MySecondBrain/.secondbrain-installer/manifest-YYYYMMDDTHHMMSSZ.json --dry-run
```

Проверка `check` работает и без шаблона: она валидирует только целевую папку.
Установщик не перезаписывает отличающиеся файлы без `--overwrite`, делает бэкап
перед заменой и пишет manifest для отката.

## Принципы

- Память принадлежит владельцу и хранится в обычных Markdown-файлах.
- `02-canonical/` — единственный источник истины, `01-inbox/` — сырые данные.
- Секреты, ключи и персональные данные в базу не записываются.
- Неизвестное помечается, а не додумывается.
