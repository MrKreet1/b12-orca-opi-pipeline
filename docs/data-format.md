# Структура данных

Как устроены папки этапов, как называются файлы расчётов и что записано в каждой колонке сводных таблиц. Нужен тем, кто разбирает результаты или добавляет свои структуры.

## Папки этапов

Имя структуры во всех папках и таблицах совпадает с именем её файла в `01_initial_structures/` без расширения, в репозитории это `b12_hexagonal_prism`. `<M>` обозначает мультиплетность.

| Папка | Папка расчёта | Имя расчёта |
|---|---|---|
| `01_initial_structures/` | стартовые геометрии `<структура>.xyz` | |
| `02_screening_r2scan3c/` | `<структура>/mult_<M>/` | `<структура>_m<M>_screen` |
| `03_refined_candidates/` | `<структура>/mult_<M>/` | `<структура>_m<M>_refine` |
| `04_frequencies/` | `<структура>/mult_<M>/` | `<структура>_m<M>_freq` |
| `05_spin_comparison/` | `<структура>/mult_<M>/opt/`, `freq/`, `sp/` | `<структура>_m<M>_spinopt`, `_spinfreq`, `_spinsp` |
| `06_highlevel_sp/` | `<структура>/mult_<M>/` | `<структура>_m<M>_highlevel` |
| `07_dlpno_check/` | `<структура>/mult_<M>/` | `<структура>_m<M>_dlpno` |
| `08_casscf_nevpt2/` | `<структура>/mult_<M>/casscf/`, `nevpt2/` | `<структура>_m<M>_casscf`, `_nevpt2` |
| `summaries/` | копии сводок всех этапов и итоговые файлы | |
| `logs/` | журналы | |

В корне каждой папки этапа лежит `summary.csv`. В `03_refined_candidates/` есть ещё `selected_candidates.csv`, в `05_spin_comparison/<структура>/` текстовое сравнение `comparison_summary.txt`.

## Файлы расчёта

| Файл | Что в нём |
|---|---|
| `<расчёт>.inp` | входной файл ORCA, его пишет OPI |
| `<расчёт>.out` | текстовый вывод ORCA; из него программа читает все числа для сводок |
| `<расчёт>.xyz` | итоговая геометрия, только у оптимизаций; во второй строке энергия |
| `<расчёт>_trj.xyz` | все шаги оптимизации подряд |
| `<расчёт>_saved.xyz` | копия итоговой геометрии, которую делает программа; именно её читает следующий этап |
| `<расчёт>.property.json` | свойства расчёта в JSON (`jsonpropfile true`): разделы `Calculation_Info`, `Calculation_Status`, `Calculation_Timings` и список `Geometries` с энергиями, геометрией, заселённостями, а у частотных расчётов ещё с матрицей Гессе и термохимией |
| `<расчёт>.json` | содержимое файла орбиталей в JSON (`jsongbwfile true`): раздел `Molecule` с атомами, зарядом, мультиплетностью и молекулярными орбиталями |
| `<расчёт>.2jsonout` | журнал программы `orca_2json`, которая создаёт этот JSON |
| `<расчёт>.bibtex`, `<расчёт>.JSON.bibtex` | списки ссылок, которые предлагает ORCA |
| `<расчёт>.densitiesinfo` | служебный двоичный файл ORCA |
| `<расчёт>.carthess` | декартова матрица Гессе оптимизатора; есть у трёх расчётов первой оптимизации, которые не сошлись |

Двоичные и временные файлы ORCA (`*.gbw`, `*.densities`, `*.hess`, `*.opt`, `*.engrad`, `*.property.txt`, `*.tmp`) в репозиторий не попадают: они перечислены в `.gitignore`. Файла орбиталей CASSCF, на который ссылается входной файл SC-NEVPT2, в репозитории поэтому нет.

## Сводки этапов

Каждый этап пишет сводку в свою папку и точную копию в `summaries/`.

| Сводка этапа | Копия в `summaries/` |
|---|---|
| `02_screening_r2scan3c/summary.csv` | `02_screening_summary.csv` |
| `03_refined_candidates/selected_candidates.csv` | `03_selected_candidates.csv` |
| `03_refined_candidates/summary.csv` | `03_refinement_summary.csv` |
| `04_frequencies/summary.csv` | `04_frequencies_summary.csv` |
| `05_spin_comparison/summary.csv` | `05_spin_comparison_summary.csv` |
| `06_highlevel_sp/summary.csv` | `06_highlevel_summary.csv` |
| `07_dlpno_check/summary.csv` | `07_dlpno_summary.csv` |
| `08_casscf_nevpt2/summary.csv` | `08_casscf_nevpt2_summary.csv` |

Строки отсортированы по возрастанию энергии, строки без энергии стоят в конце. Логические значения записаны как `True`, `False` или пустая строка. Пути в сохранённых файлах записаны от корня репозитория с обратной косой чертой, например `04_frequencies\b12_hexagonal_prism\mult_1`; при новом запуске программа пишет полные пути.

Колонки, которые есть во всех сводках:

| Колонка | Что в ней |
|---|---|
| `structure_name` | имя структуры |
| `multiplicity`, `charge` | мультиплетность и заряд |
| `relative_energy_kj_mol` | энергия относительно наименьшей в этой же таблице, кДж/моль, четыре знака |
| `job_dir` | папка расчёта |
| `mode` | `run`, если ORCA запускалась; `write_input`, если этап шёл с `--dry-run` |
| `atom_count`, `formula` | число атомов и формула по файлу геометрии, `12` и `B12` |

В сводках, где на строку приходится один расчёт (первая оптимизация, отбор, уточнение, частоты, одноточечный расчёт, DLPNO-CCSD(T)), есть ещё:

| Колонка | Что в ней |
|---|---|
| `level_of_theory` | уровень теории: `r2SCAN-3c`, `PBE0-D4/def2-TZVPP` или `DLPNO-CCSD(T)/def2-TZVPP` |
| `task` | тип расчёта: `OPT`, `FREQ` или `SP` |
| `normal_termination` | есть ли в выводе `ORCA TERMINATED NORMALLY` |
| `final_energy_eh` | последняя `FINAL SINGLE POINT ENERGY` вывода, Eh |
| `input_file`, `output_file` | пути к `.inp` и `.out` |

Колонки отдельных сводок:

| Сводка | Колонка | Что в ней |
|---|---|---|
| первая оптимизация | `source_xyz` | стартовая геометрия |
| | `optimization_converged` | есть ли в выводе `THE OPTIMIZATION HAS CONVERGED` |
| | `optimized_xyz` | сохранённая итоговая геометрия `_saved.xyz` |
| отбор | `selection_reason` | значения `top_n` и `energy_window_kj_mol`, при которых шёл отбор; остальные колонки как у первой оптимизации |
| уточнение | `source_geometry` | геометрия, с которой начиналось уточнение |
| | `optimization_converged`, `refined_xyz` | сходимость и сохранённая уточнённая геометрия |
| частоты | `source_geometry` | геометрия, для которой считались частоты |
| | `nimag` | число отрицательных частот |
| | `minimum_confirmed` | `True`, если `nimag` равно нулю |
| | `min_frequency_cm-1`, `max_frequency_cm-1` | наименьшая и наибольшая частота из блока `VIBRATIONAL FREQUENCIES`. В блок входят шесть нулевых значений для сдвигов и вращений, поэтому у минимума наименьшая равна `0.0` |
| | `zero_point_energy_eh` | энергия нулевых колебаний, строка `Zero point energy` |
| | `thermal_correction_eh` | строка `Total thermal correction` |
| | `gibbs_free_energy_eh` | строка `Final Gibbs free energy` |
| одноточечный расчёт | `geometry` | геометрия расчёта |
| | `s2` | первое значение `<S**2>` в выводе; у синглетов пусто |
| DLPNO-CCSD(T) | `geometry`, `s2` | как выше |
| | `t1_diagnostic` | диагностика T1; в сохранённой сводке пусто, причина в [methodology.md](methodology.md#ограничения) |

В сводке сравнения мультиплетностей по строке на мультиплетность, а колонки сгруппированы по трём расчётам:

| Колонка | Что в ней |
|---|---|
| `seed_geometry` | исходная геометрия, общая для всех мультиплетностей |
| `optimized_xyz` | геометрия после оптимизации в этой мультиплетности |
| `opt_level`, `freq_level`, `sp_level` | уровни теории трёх расчётов |
| `opt_normal_termination`, `opt_energy_eh` | оптимизация |
| `freq_normal_termination`, `freq_energy_eh`, `nimag`, `minimum_confirmed` | частоты |
| `sp_normal_termination`, `sp_energy_eh`, `s2` | одноточечный расчёт |
| `opt_output_file`, `freq_output_file`, `sp_output_file` | пути к трём `.out` |

Относительная энергия в этой сводке считается по `sp_energy_eh`.

В сводке `08_casscf_nevpt2/summary.csv`:

| Колонка | Что в ней |
|---|---|
| `geometry` | геометрия расчёта |
| `casscf_level`, `nevpt2_level` | `CASSCF` и `SC-NEVPT2` |
| `casscf_energy_eh`, `nevpt2_energy_eh` | энергии двух шагов; относительная энергия считается по `nevpt2_energy_eh` |
| `casscf_normal_termination`, `nevpt2_normal_termination` | нормальное завершение каждого шага |
| `occupation_numbers` | заселённости активных орбиталей; в сохранённой сводке пусто |
| `casscf_output_file`, `nevpt2_output_file` | пути к двум `.out` |

## Итоговые файлы

`summaries/final_method_comparison.csv`: по строке на этап, в строке расчёт с наименьшей энергией из сводки этого этапа.

| Колонка | Что в ней |
|---|---|
| `method` | имя этапа: `screening`, `refinement`, `frequencies`, `spin_comparison`, `highlevel_sp`, `dlpno_check`, `casscf_nevpt2` |
| `structure_name`, `multiplicity` | структура и мультиплетность лучшей строки |
| `energy_key` | из какой колонки сводки взята энергия |
| `energy_eh` | энергия, Eh |
| `summary_file` | путь к сводке этапа |

`summaries/final_conclusion.txt` содержит то же текстом: название проекта и по строке на этап. Если сводки нет или в ней нет энергий, в строке стоит `no data` или `no converged energies`.

`05_spin_comparison/<структура>/comparison_summary.txt`: мультиплетность с наименьшей энергией и для каждой мультиплетности энергия одноточечного расчёта и разность в Eh, кДж/моль и эВ.

## Журналы

`logs/pipeline_events.log` ведётся для всех этапов сразу. Каждая строка начинается с даты и времени, дальше `START`, `END` или `ERROR`, имя этапа, для отдельного расчёта его имя и итог (`normal_termination`, `energy`).

В журналы с именами этапов пишутся отметки начала и конца этапа и по строке на расчёт. У двух этапов таких файлов по два: отметки идут в `logs/dlpno_check.log` и `logs/highlevel_sp.log`, строки расчётов в `logs/dlpno.log` и `logs/highlevel.log`. Файла `highlevel_sp.log` в репозитории нет.

Журналы только дополняются. В сохранённых файлах есть строки от нескольких запусков, часть из них без даты, хотя текущий код пишет дату всегда.
