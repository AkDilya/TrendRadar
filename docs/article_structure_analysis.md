# Структура статей Elsevier и шаблон для статьи о TrendRadar

## 1. Как велся поиск

Исходная ссылка — каталог журналов Elsevier с запросом `computer vision`:

```
https://www.elsevier.com/products/journals?query=computer+vision&page=1&sortBy=relevance++sci-hub
```

Два уточнения по ссылке:

1. `sortBy=relevance++sci-hub` — некорректное значение сортировки (`sci-hub` «приклеился» к параметру). Из-за этого каталог бесконечно показывал «Fetching search results». Рабочая ссылка: `...&sortBy=relevance`.
2. Каталог возвращает **журналы**, а не статьи. Статьи находятся на ScienceDirect, но прямой доступ к нему из автоматизированного браузера заблокирован капчей. Поэтому полные тексты открытых статей тех же журналов Elsevier были взяты через **Europe PMC** (публичный репозиторий, разрешение Elsevier на open access). Pirate-зеркала не использовались.

Каталог по запросу `computer vision` выдал **56 журналов**. Наиболее релевантные:

| Журнал | Impact Factor | CiteScore | Принятие | Доступ |
|---|---|---|---|---|
| Computer Vision and Image Understanding | 3.6 | 7.2 | 9% | Hybrid OA |
| Image and Vision Computing | 5.0 | 7.7 | 10% | Hybrid OA |
| Information Sciences | 6.0 | 14.6 | 9% | Hybrid OA |
| Computer Aided Geometric Design | 1.7 | 3.3 | 18% | Hybrid OA |
| OpenImage | — | — | — | Open Access |

## 2. Найденные статьи и их структура

### 2.1. A survey on computer vision based human analysis in the COVID-19 era

*Image and Vision Computing*, 2023, DOI [10.1016/j.imavis.2022.104610](https://doi.org/10.1016/j.imavis.2022.104610), [PMC9755265](https://pmc.ncbi.nlm.nih.gov/articles/PMC9755265/).

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Taxonomy on Computer Vision based Human Analysis (CVHA) for COVID-19
3. Survey of CVHA techniques in the COVID-19 era
   3.1 Face/mask detection … 3.14 Synthetic data generation and mask removal
4. Datasets
5. Open issues & future challenges
   5.1 Self-adaptation … 5.5 Ethics and privacy
6. Conclusion
Declaration of Competing Interest → Data availability → References → Acknowledgements
```

### 2.2. FMD-Yolo: An efficient face mask detection method for COVID-19 prevention and control in public

*Image and Vision Computing*, 2022, DOI [10.1016/j.imavis.2021.104341](https://doi.org/10.1016/j.imavis.2021.104341), [PMC8612756](https://pmc.ncbi.nlm.nih.gov/articles/PMC8612756/).

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Related work (2.1–2.3: feature extractor, FPN, YOLO)
3. Detailed implementations of proposed FMD-Yolo (3.1–3.4)
4. Experiments and discussions (4.1–4.4: environment, datasets, metrics, results)
5. Conclusion
Declaration of Competing Interest → Footnotes → References
```

### 2.3. Progressive ShallowNet for large scale dynamic and spontaneous facial behaviour analysis in children

*Image and Vision Computing*, 2022, DOI [10.1016/j.imavis.2022.104375](https://doi.org/10.1016/j.imavis.2022.104375), [PMC8762815](https://pmc.ncbi.nlm.nih.gov/articles/PMC8762815/).

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Related work
3. Progressive light weight ShallowNet (3.1 Child–computer interaction, 3.2 Dataset)
4. Experiment (4.1 Network parameter, 4.2 Results, 4.3 Discussion)
5. Conclusion
Credit author statement → Declaration of Competing Interest → References
```

### 2.4. Automatic online news monitoring and classification for syndromic surveillance

*Decision Support Systems* (Elsevier), DOI [10.1016/j.dss.2009.04.016](https://doi.org/10.1016/j.dss.2009.04.016), [PMC7114309](https://pmc.ncbi.nlm.nih.gov/articles/PMC7114309/).

**Это ближайший аналог по теме TrendRadar**: мониторинг онлайн-новостей, сбор данных, классификация и оценка системы.

```
Title → Authors / Affiliations → Abstract → Keywords
1. Introduction
2. Literature review
   2.1 Syndromic surveillance
   2.2 News-based syndromic surveillance systems for infectious diseases
   2.3 Online data acquisition
   2.4 Text document representation
   2.5 Feature selection used in text classification
   2.6 Research gaps
   2.7 Research questions
3. System design and architecture: News monitoring and classification
   3.1 Data acquisition
   3.2 Document representation and feature selection
   3.3 Classification and evaluation
4. Experimental study: FMD news monitoring and classification
   4.1 Automatic online FMD news monitoring
   4.2 Testbed for automatic FMD news classification
   4.3 Hypotheses
   4.4 Experiment results
5. Discussions
6. Conclusions and future directions
References → Acknowledgments
```

## 2.5. Повторная проверка прямо на ScienceDirect

При повторном заходе капча не появилась — страница открылась после обычной перезагрузки, поэтому помощь с капчей не потребовалась. Прямые страницы статей подтвердили структуру, полученную через Europe PMC:

1. **Data driven computer vision oriented image signal processing pipeline configuration** — *Neurocomputing* (Elsevier), DOI [10.1016/j.neucom.2026.134761](https://doi.org/10.1016/j.neucom.2026.134761), [страница статьи](https://www.sciencedirect.com/science/article/pii/S0925231226021594):

```
Article preview → Abstract → Keywords → Introduction
→ Traditional ISP pipeline → Dataset preparation → Datasets
→ Experimental results → Discussion → Conclusion
→ CRediT authorship contribution statement → Declaration of competing interest → References (42)
```

2. **Design, modeling, and validation of a computer-vision-enabled 3D-printed soft robotic glove for stroke telerehabilitation** — *iScience* (Elsevier, open access), DOI [10.1016/j.isci.2026.118006](https://doi.org/10.1016/j.isci.2026.118006), [страница статьи](https://www.sciencedirect.com/science/article/pii/S2589004226033894):

```
Highlights → Summary → Graphical abstract → Keywords → Subject areas
→ Introduction → Results → Discussion → Resource availability
→ Acknowledgments → Author contributions → Declaration of interests
→ Declaration of generative AI … → STAR★Methods → References
```

Журнал *iScience* использует другой порядок (результаты до раздела методов, STAR Methods в конце). Для статьи о TrendRadar выбран классический вариант журналов *Neurocomputing* / *Image and Vision Computing*: методы до результатов.

## 3. Общий шаблон (IMRaD в стиле Elsevier)

Все четыре статьи используют одну и ту же логику:

| Блок | Что содержит | Как перенести на TrendRadar |
|---|---|---|
| Title | Краткое название + система/метод в названии | «TrendRadar: …» |
| Abstract | 1 абзац: контекст → проблема → метод → результат → вывод | Описать стек, источники, LLM, персонализацию |
| Keywords | 5–7 через запятую | technology trends, news monitoring, MongoDB, FastAPI, LLM, Ollama, recommendation |
| 1. Introduction | Актуальность, проблема, вклад, план статьи | Информационная перегрузка IT-новостей, разрозненность источников |
| 2. Literature review / Related work | Таксономия, сравнение подходов, research gaps, research questions | Обзор HN/Dev.to-агрегаторов, news monitoring, LLM-саммари, RQ1–RQ3 |
| 3. System design and architecture | Схема, источники данных, модули, хранилище | 5 сервисов Docker, поток данных, схема MongoDB |
| 4. Proposed method / Implementation | Алгоритмы, формулы, параметры | Фильтр по ключевым словам, NER, тональность, промпт саммари, формула ранжирования |
| 5. Experimental study | Набор данных, окружение, метрики, гипотезы | Hacker News + Dev.to, Docker, Ollama, проверка endpoint'ов |
| 6. Results | Таблицы, графики, сравнение | Таблица проверки API, покрытие фильтра, пример саммари |
| 7. Discussion | Ограничения, угрозы валидности, сравнение | 0.5B-модель, узкий фильтр, отсутствие аутентификации Mongo |
| 8. Conclusion + future directions | Вывод и дальнейшая работа | Telegram-бот, Mini App, расширение таксономии |
| Declarations | Competing interest, data availability, author statement | Стандартный блок в конце |

**Стилистические признаки:** безличные конструкции и прошедшее время в методе/результатах; Research Questions и Hypotheses выносятся в отдельные пункты; каждое утверждение о результате подкреплено таблицей/рисунком/ числом; обороты типа *"In this paper, we propose…"*, *"The results demonstrate…"*, *"Several limitations remain…"*; ссылки оформляются по DOI.

Готовый текст статьи по этому шаблону — [TrendRadar: статья](./article_trendradar.md).
