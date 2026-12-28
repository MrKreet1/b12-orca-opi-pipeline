<div align="center">

# Расчёт кластера B12 в ORCA через OPI: от r2SCAN-3c до DLPNO-CCSD(T)

![ORCA 6.1.1](https://img.shields.io/badge/ORCA-6.1.1-1f6feb?style=flat-square) ![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white) ![OPI](https://img.shields.io/badge/OPI-8250df?style=flat-square) ![r2SCAN-3c](https://img.shields.io/badge/r2SCAN--3c-8250df?style=flat-square) ![DLPNO-CCSD(T)](https://img.shields.io/badge/DLPNO--CCSD%28T%29-8250df?style=flat-square) ![CASSCF / SC-NEVPT2](https://img.shields.io/badge/CASSCF_%2F_SC--NEVPT2-8250df?style=flat-square)

[Документация](#документация) · [Результаты](#результаты) · [Что в репозитории](#что-в-репозитории) · [Запуск](#запуск) · [Настройки](#настройки)

</div>

Программа на Python для поэтапного расчёта кластера `B12` в ORCA 6.1.1 через ORCA Python Interface (OPI). Стартовые геометрии оптимизируются на `r2SCAN-3c`, низкоэнергетические кандидаты отбираются и уточняются, минимумы проверяются по частотам. Для отобранных структур считается энергия на `PBE0-D4/def2-TZVPP`, `DLPNO-CCSD(T)/def2-TZVPP` и, если нужно, `CASSCF` с `SC-NEVPT2`. Схема продолжает более ранний расчёт для `B6`.

Пока посчитана одна стартовая геометрия, гексагональная призма `b12_hexagonal_prism`. Для неё найден синглетный минимум с энергией `-297.794408679592 Eh` на `r2SCAN-3c`, мнимых частот нет (`nimag = 0`).

## Документация

| Документ | О чём |
|---|---|
| [Методика расчёта](docs/methodology.md) | Уровни теории по этапам, отбор кандидатов, проверка минимума, ограничения |
| [Настройки](docs/configuration.md) | Все ключи файла настроек: значения по умолчанию и на что они влияют |
| [Структура данных](docs/data-format.md) | Папки этапов, файлы расчёта и колонки всех сводных таблиц |
| [Запуск](docs/usage.md) | Установка, команды запуска этапов, время счёта и типичные сбои |

## Результаты

Синглет `b12_hexagonal_prism` по этапам:

| Этап | Метод | Энергия, Eh | Примечание |
| --- | --- | ---: | --- |
| Первая оптимизация | r2SCAN-3c | -297.793921656920 | оптимизация не сошлась |
| Уточнение геометрии | r2SCAN-3c | -297.794408679592 | оптимизация сошлась |
| Частоты | r2SCAN-3c | -297.794408679930 | `nimag = 0`, частоты 0.00–1325.78 cm-1, ZPE 0.04930687 Eh, энергия Гиббса -297.77613518 Eh |
| Одноточечный расчёт | PBE0-D4/def2-TZVPP | -297.606944496257 | |
| Одноточечный расчёт | DLPNO-CCSD(T)/def2-TZVPP | -297.135984193233 | |
| Одноточечный расчёт | CASSCF | -295.928927541449 | |
| Одноточечный расчёт | SC-NEVPT2 | -297.050127607406 | |

Мультиплетности 1, 3 и 5. Первые два столбца относятся к первой оптимизации, остальные к отдельному этапу сравнения, который запускался один раз как проверка:

| Мультиплетность | Первая оптимизация, r2SCAN-3c, Eh | ΔE, kJ/mol | Сравнение, PBE0-D4/def2-TZVPP, Eh | ΔE, kJ/mol | nimag | `<S^2>` |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | -297.793921656920 | 0.0000 | -297.606945704388 | 0.0000 | 0 | |
| 3 | -297.727313269881 | 174.8803 | -297.587246435772 | 51.7204 | 0 | 2.036319 |
| 5 | -297.569949410132 | 588.0390 | -297.534632840554 | 189.8574 | 0 | 6.054539 |

Глобальный минимум `B12` этим расчётом не установлен: стартовая геометрия одна, другие изомеры не сравнивались, а дорогие методы запускались только для этой структуры.

Сводные таблицы лежат в `summary.csv` в папке каждого этапа и в [summaries/final_method_comparison.csv](summaries/final_method_comparison.csv), краткий итог в [summaries/final_conclusion.txt](summaries/final_conclusion.txt). Оптимизированная геометрия: [b12_hexagonal_prism_m1_refine_saved.xyz](03_refined_candidates/b12_hexagonal_prism/mult_1/b12_hexagonal_prism_m1_refine_saved.xyz).

## Что в репозитории

| Путь | Что внутри |
| --- | --- |
| `01_initial_structures/` | Стартовые геометрии `*.xyz` |
| `02_screening_r2scan3c/` | Первая оптимизация на `r2SCAN-3c` для мультиплетностей 1, 3, 5 |
| `03_refined_candidates/` | Отобранные кандидаты и уточнение их геометрии |
| `04_frequencies/` | Расчёт частот |
| `05_spin_comparison/` | Сравнение мультиплетностей, необязательный этап |
| `06_highlevel_sp/` | Энергия на `PBE0-D4/def2-TZVPP` |
| `07_dlpno_check/` | Энергия на `DLPNO-CCSD(T)/def2-TZVPP` |
| `08_casscf_nevpt2/` | `CASSCF` и `SC-NEVPT2` |
| `src/b12_pipeline/` | Код: сборка входных файлов через OPI, запуск, разбор `*.out`, сводки |
| `b12_pipeline/` | Заглушка, с которой `python -m b12_pipeline.cli` работает из корня без установки |
| `scripts/` | Скрипты запуска отдельных этапов |
| `config/` | Настройки |
| `summaries/` | Сводки по всем этапам |
| `logs/` | Журналы запусков |
| `tests/` | Тесты разбора вывода ORCA и отбора кандидатов |

В папке каждого этапа расчёты лежат по пути `<структура>/mult_<M>/`, там же входной файл и вывод ORCA `*.out`.

## Запуск

Нужны Python 3.11 или новее, ORCA 6.1.1 и пакет OPI. Перед запуском укажите в конфиге путь к ORCA (`resources.orca_path`) и при необходимости к MPI (`resources.mpi_path`). Стартовые геометрии положите в `01_initial_structures/`.

Проверка без расчётов, создаются только входные файлы ORCA. В папке с сохранёнными результатами эта команда перезапишет `summary.csv` строками без энергий, поэтому запускайте её в копии (см. [порядок работы](docs/usage.md)):

```powershell
python -m b12_pipeline.cli full --config config/b12_config.example.json --dry-run
```

Весь расчёт:

```powershell
python scripts/run_full_pipeline.py --config config/b12_config.example.json
```

По этапам:

```powershell
python scripts/run_screening.py --config config/b12_config.example.json
python scripts/select_candidates.py --config config/b12_config.example.json
python scripts/run_refinement.py --config config/b12_config.example.json
python scripts/run_frequencies.py --config config/b12_config.example.json
python scripts/run_highlevel_sp.py --config config/b12_config.example.json
python scripts/run_dlpno_check.py --config config/b12_config.example.json
python scripts/run_casscf_nevpt2.py --config config/b12_config.example.json
python scripts/build_final_reports.py --config config/b12_config.example.json
```

Сравнение мультиплетностей в команду `full` по умолчанию не входит. Его можно запустить отдельно или включить в конфиге параметром `"enable_spin_comparison": true`:

```powershell
python scripts/run_spin_comparison.py --config config/b12_config.example.json
```

После перезапуска одного этапа итоговые сводки собираются заново:

```powershell
python -m b12_pipeline.cli finalize --config config/b12_config.i5_14600kf.json
```

Команды рассчитаны на запуск из корня репозитория. Для запуска из другой папки установите пакет: `python -m pip install -e .`

Ход расчёта пишется в `logs/pipeline_events.log`:

```powershell
Get-Content .\logs\pipeline_events.log -Tail 30 -Wait
Get-Process | Where-Object { $_.ProcessName -match 'orca|mpirun|orterun' }
```

## Настройки

Два конфига: [config/b12_config.example.json](config/b12_config.example.json) и [config/b12_config.i5_14600kf.json](config/b12_config.i5_14600kf.json) для процессора Intel Core i5-14600KF.

| Параметр | Что задаёт |
| --- | --- |
| `charge` | Заряд |
| `screening_multiplicities` | Мультиплетности на первой оптимизации |
| `enable_spin_comparison`, `spin_comparison_multiplicities` | Сравнение мультиплетностей |
| `resources.nprocs`, `resources.maxcore_mb` | Число процессов и память на процесс |
| `resources.stage_resources` | То же отдельно для каждого этапа |
| `selection.top_n`, `selection.energy_window_kj_mol` | Сколько кандидатов и в каком окне энергий от лучшего идёт на уточнение |
| `casscf.nel`, `casscf.norb` | Активное пространство для `CASSCF` |

Ресурсы в профиле для i5-14600KF: 8 процессов на оптимизацию и частоты, 10 на одноточечные расчёты `PBE0-D4/def2-TZVPP`, 8 процессов и `2500 MB` на процесс для `DLPNO-CCSD(T)`, 6 на `CASSCF` и `SC-NEVPT2`. Если памяти меньше `32 GB`, уменьшите `maxcore_mb`.

## Ограничения

- Первый запуск `DLPNO-CCSD(T)` завершился ошибкой по памяти на расчёте тройных возбуждений. После снижения ресурсов этапа до `8` процессов и `2500 MB` на процесс расчёт прошёл нормально.
- Активное пространство для `CASSCF` и `SC-NEVPT2` задаётся в конфиге, для `B12` его может понадобиться подбирать.
- Частоты, заселённости орбиталей и часть диагностик берутся из текстового вывода ORCA. При нестандартном формате `.out` сводки стоит проверить вручную.
