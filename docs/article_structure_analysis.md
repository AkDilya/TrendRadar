# Патерны структуры научных статей Elsevier

## 1. Выборка

Анализ основан на шести открытых публикациях в журналах Elsevier, относящихся к темам компьютерного зрения, анализа социальных медиа и мониторинга новостей.

| № | Статья | Журнал | DOI |
|---|---|---|---|
| 1 | A survey on computer vision based human analysis in the COVID-19 era | Image and Vision Computing | 10.1016/j.imavis.2022.104610 |
| 2 | FMD-Yolo: An efficient face mask detection method for COVID-19 prevention and control in public | Image and Vision Computing | 10.1016/j.imavis.2021.104341 |
| 3 | Progressive ShallowNet for large scale dynamic and spontaneous facial behaviour analysis in children | Image and Vision Computing | 10.1016/j.imavis.2022.104375 |
| 4 | Automatic online news monitoring and classification for syndromic surveillance | Decision Support Systems | 10.1016/j.dss.2009.04.016 |
| 5 | Data driven computer vision oriented image signal processing pipeline configuration | Neurocomputing | 10.1016/j.neucom.2026.134761 |
| 6 | Design, modeling, and validation of a computer-vision-enabled 3D-printed soft robotic glove for stroke telerehabilitation | iScience | 10.1016/j.isci.2026.118006 |

Тематическая выборка охватывает три типа работ: обзор (№1), прикладное исследование (№2, 3, 5, 6) и системная работа по мониторингу данных (№4). Это позволяет отделить устойчивые структурные патерны от жанровых и журнальных особенностей.

## 2. Структура статей выборки

### Статья 1 (обзор)

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Taxonomy on Computer Vision based Human Analysis (CVHA)
3. Survey of CVHA techniques (14 тематических подпунктов)
4. Datasets
5. Open issues & future challenges (5 подпунктов)
6. Conclusion
Declarations → Data availability → References → Acknowledgements
```

### Статья 2 (прикладное исследование)

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Related work (Feature extractor, Feature pyramid network, YOLO)
3. Detailed implementations of proposed FMD-Yolo (4 подпункта)
4. Experiments and discussions (environment, datasets, metrics, results)
5. Conclusion
Declarations → References
```

### Статья 3 (прикладное исследование)

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Related work
3. Progressive light weight ShallowNet (Child–computer interaction, Dataset)
4. Experiment (Network parameter, Results, Discussion)
5. Conclusion
Credit author statement → Declarations → References
```

### Статья 4 (системная работа)

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Literature review (Syndromic surveillance, News-based systems,
   Online data acquisition, Document representation, Feature selection,
   Research gaps, Research questions)
3. System design and architecture (Data acquisition, Representation,
   Classification and evaluation)
4. Experimental study (Monitoring, Testbed, Hypotheses, Results)
5. Discussions
6. Conclusions and future directions
References → Acknowledgments
```

### Статья 5 (прикладное исследование)

```
Title → Authors / Affiliations → Abstract → Keywords
Introduction → Method (Traditional ISP pipeline)
→ Dataset preparation → Datasets → Experimental results
→ Discussion → Conclusion
CRediT authorship contribution statement → Declaration of competing interest → References
```

### Статья 6 (журнал iScience)

```
Highlights → Summary → Graphical abstract → Keywords → Subject areas
→ Introduction → Results → Discussion → Resource availability
→ Acknowledgments → Author contributions → Declarations
→ Declaration of generative AI … → STAR★Methods → References
```

## 3. Выявленные патерны

| № | Патерн | Проявление в выборке |
|---|---|---|
| P1 | Двухуровневый заголовочный блок | Название, затем авторы и аффилиации; в журнальных шаблонах — отдельные блоки Highlights / Graphical abstract |
| P2 | Саммари как «сдвиг» (moves) | Один абзац: контекст → проблема → подход → результат → вывод. Присутствует во всех шести статьях |
| P3 | Ключевые слова | 4–7 терминов, перечисленных после аннотации и вынесенных в отдельный подраздел |
| P4 | Введение с перечнем вкладов | Проблема формулируется до описания метода; вклад перечисляется явно (обычно 3–4 пункта) |
| P5 | Иерархия обзора литературы | Раздел делится по темам или по компонентам предлагаемого решения; в обзоре выделяется отдельная таксономия |
| P6 | Явные исследовательские вопросы | Характерно для системных работ: Research gaps и Research questions выносятся в отдельные пункты перед архитектурой |
| P7 | Архитектурный раздел | Описание потока данных и компонентов предшествует алгоритмическим деталям и эксперименту |
| P8 | Разбиение метода по компонентам | Названия подпунктов повторяют названия блоков системы (Feature extractor, En-PAN, Dataset preparation) |
| P9 | Фиксированная последовательность эксперимента | Окружение → наборы данных → метрики → результаты → обсуждение. Порядок устойчив во всех прикладных статьях |
| P10 | Отделение результата от интерпретации | Либо независимые разделы Results и Discussion, либо объединённый «Experimental results and discussions» |
| P11 | Заключение с направлением развития | Conclusion почти всегда сопровождается future directions или open issues |
| P12 | Декларации перед списком литературы | Competing interest, Data availability, Author contribution / CRediT, Acknowledgments, generative AI statement |
| P13 | Нумерованные ссылки с DOI | Список литературы пронумерован; ссылки в тексте — по номеру, полные указания включают DOI |
| P14 | Визуальный язык | Таблицы и рисунки пронумерованы и имеют подписи; на каждое количественное утверждение есть ссылка на таблицу/рисунок |
| P15 | Безличный стиль | Прошедшее время и пассивные конструкции в разделах метода и результатов; формулировки типа «In this paper, we propose…», «The results demonstrate…» |

## 4. Устойчивое ядро и вариации

**Устойчивое ядро** (совпадает у всех шести статей): заголовочный блок → аннотация → ключевые слова → Introduction → обзор предметной области → метод решения → результаты → обсуждение → Conclusion → декларации → References.

**Вариации первого блока.** Журналы добавляют собственные обязательные элементы: Highlights, Graphical abstract, Subject areas (iScience), CRediT authorship contribution statement (Neurocomputing), Credit author statement (Image and Vision Computing). Эти элементы меняются от журнала к журналу, но не затрагивают ядро.

**Вариации в порядке следования.** В классической схеме метод предшествует результатам. В журнале iScience раздел STAR★Methods вынесен в конец, а Results и Discussion следуют сразу после Introduction. Независимо от порядка сохраняется логическая связь: каждое утверждение о результате подкреплено разделом, описывающим метод его получения.

**Жанровые вариации.** В обзорной работе таксономия становится самостоятельным разделом, а количество тематических подпунктов достигает 14. В системной работе появляются Research gaps и Research questions, а раздел архитектуры детализируется на Data acquisition, Representation и Evaluation. В прикладной работе метод дробится по компонентам модели, а эксперимент — по окружению, наборам данных и метрикам.

## 5. Применение патернов

Выделенные патерны задают структуру статьи о системе мониторинга технологических трендов:

| Патерн | Соответствие в статье |
|---|---|
| P1, P2, P3 | Название с именем системы, аннотация по модели «контекст → проблема → подход → эффект», ключевые слова |
| P4, P5, P6 | Introduction с перечнем вкладов, обзор аналогов, Research gaps и RQ1–RQ3 |
| P7, P8 | Раздел архитектуры с потоком данных и описанием хранилища; метод по компонентам конвейера |
| P9, P10 | Окружение и направления оценки отделены от результатов проектирования |
| P11, P12, P13 | Conclusion с разделом перспективных направлений, блок деклараций, ссылки с DOI |

Итоговый текст — [статья на русском языке](./article_trendradar_ru.md).
