# NLP Data Preparation & Synthetic Text Generation

Командный хакатонный прототип: подготовка русскоязычных официальных писем к задачам обработки текста и генерация новых примеров по классам.

## Components

| File | Purpose |
| --- | --- |
| [Full_preprocessing.ipynb](Full_preprocessing.ipynb) | Notebook для полного препроцессинга |
| [partial_cleaning.ipynb](partial_cleaning.ipynb) | Notebook с экспериментами очистки |
| [cleaning_long_texts.py](cleaning_long_texts.py) | Ограничение длины по 95-му перцентилю с сохранением плейсхолдеров |
| [deleting_repetitions.py](deleting_repetitions.py) | Удаление длинных повторов слов вне плейсхолдеров |
| [generation_llm.py](generation_llm.py) | Функция генерации синтетических писем через локальную Mistral / Ollama |

## Local preprocessing

Python 3:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install numpy
python cleaning_long_texts.py
```

Скрипту нужен локальный `dataset_modified.json` со списком записей и полем `text`. Результат записывается в `dataset_modified_shortened.json`. Для генерации требуется Ollama, Python-пакет ollama и модель `mistral:7b-instruct-v0.2-q4_0`; модуль генерации является фрагментом экспериментального пайплайна, не самостоятельным CLI.

## Scope

Репозиторий содержит исследовательские скрипты, а не законченный сервис. Не публикуйте оригинальные письма, персональные данные и необезличенные датасеты. Метрики эффективности синтетики здесь не заявлены.

[Портфолио](https://viktoriavodovozova.github.io/)
