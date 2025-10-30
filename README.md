# Документация по схемам, моделям и по разделу отчетов (Reports)

## Обзор

Полная техническая документация по модулю отчетов системы анализа поведения версии 1.0. Документация охватывает:

- **Универсальную структуру схем и моделей** - базовую архитектуру Item/MetaBase
- **Функциональность отчетов** - создание, просмотр, редактирование, удаление
- **Анализ поведенческих паттернов** - детекция аффилиативного и агонистического поведения
- **Сравнение AI и Human результатов** - верификация профайлером
- **Работу с данными** - сервисы, API, Demo режим, localStorage
- **UI компоненты** - список, детальный просмотр, wizard создания, редактор

Документация содержит подробное описание архитектуры, потоков данных и ключевых частей кода с объяснениями на логическом и синтаксическом уровне.

## Структура документации

Документация состоит из 8 файлов общим объемом 206 KB:

### 01-schemas.md (16 KB)
**Документация по JSON схемам**

Содержание:
- Базовая схема `schema.json` с универсальной структурой Item и MetaBase
- Схема отчетов `report-schema.json` с наследованием
- Рекурсивная структура через oneOf и $ref
- Расширяемость через additionalProperties
- Использование схем в TypeScript коде
- Построение форм из схем

Ключевые темы:
- JSON Schema Draft-07 синтаксис
- Наследование через allOf
- Рекурсия через $ref
- Разрешение ссылок через schema-resolver

### 02-models.md (20 KB)
**Документация по TypeScript моделям**

Содержание:
- Базовые интерфейсы `model.ts`: Item, MetaBase, ItemList
- Модели отчетов `report.model.ts`: Report, ReportData, типы анализа
- Index signatures для расширяемости
- TypeScript extends для наследования
- Union types и literal types
- Соответствие JSON Schema и TypeScript

Ключевые темы:
- TypeScript интерфейсы и типы
- Наследование через extends
- Optional chaining
- Type guards
- Utility types (Partial, Pick, Omit, Required)

### 03-services.md (25 KB)
**Документация по сервисам отчетов**

Содержание:
- `ReportDataService` - фасад с выбором источника данных
- `ReportApiService` - работа с HTTP API
- `ReportDemoService` - локальные данные с localStorage
- Паттерн Fallback при ошибках API
- BehaviorSubject для реактивного состояния
- Immutability и операции с данными

Ключевые темы:
- Angular Dependency Injection
- RxJS Observable и BehaviorSubject
- HttpClient и REST API
- localStorage для персистентности
- Паттерн Facade
- Обработка ошибок через catchError

### 04-components.md (32 KB)
**Документация по компонентам отчетов**

Содержание:
- `ListComponent` - список с сортировкой
- `DetailComponent` - детальный просмотр с трансформацией данных
- `WizardComponent` - многошаговое создание отчета
- Angular lifecycle hooks
- Реактивные формы (FormGroup, FormBuilder)
- Material Design компоненты

Ключевые темы:
- Angular @Component декоратор
- ngOnInit и lifecycle
- Reactive Forms
- Material Table, Sort, Stepper
- Router navigation
- Template syntax (binding, pipes, directives)
- SelectionModel для выбора

### 05-data-flows.md (23 KB)
**Документация по потокам данных и обработке**

Содержание:
- Поток загрузки списка отчетов
- Поток детального просмотра
- Поток создания нового отчета
- Реактивное обновление через BehaviorSubject
- Локальная персистентность через localStorage
- Обработка ошибок и Fallback
- Диаграммы состояний отчета

Ключевые темы:
- Unidirectional Data Flow
- Reactive Programming
- Optimistic UI
- Асинхронные операции
- Lifecycle отчета (pending → processing → ready/failed)
- Graceful degradation

### 06-file-reference.md (23 KB)
**Пофайловая документация с ключевыми частями кода**

Содержание:
- Справочник по всем файлам проекта
- Ключевые части кода с объяснениями
- Синтаксические конструкции
- Логические решения
- Паттерны и принципы

Охватывает:
- Схемы (schemas/)
- Модели (models/)
- Сервисы (services/)
- JSON схемы для форм
- Компоненты (list, detail, wizard)
- Шаблоны HTML
- Принципы кодовой базы

### 07-report-files-detailed.md (50 KB)
**Детальная документация по каждому файлу раздела Report**

Содержание:
- Полное описание всех 28 файлов из `/pages/report/`
- Назначение каждого файла
- Размер и структура
- Полный код ключевых частей
- Импорты и зависимости
- Методы и их логика

Охватывает:
- Сервисы: data.service.ts, api.service.ts, demo.service.ts
- JSON Schemas: add/update/delete-report.schema.ts
- List компонент: .ts, .html, .css
- Detail компонент: .ts, .html, .css
- Wizard компонент: .ts, .html, .css
- Editor компонент: .ts, .html, .css
- JSON data файлы: demo.json, behavior-patterns.json, analysis-*.json и др.

## Индивидуальная пофайловая документация

Директория `report-files/` содержит отдельную детальную документацию для каждого ключевого файла:

### Сервисы

- **[data.service.ts.md](report-files/data.service.ts.md)** - Фасадный сервис с автоматическим fallback
- **[api.service.ts.md](report-files/api.service.ts.md)** - HTTP клиент для REST API
- **[demo.service.ts.md](report-files/demo.service.ts.md)** - Demo режим с BehaviorSubject и детекцией поведения

### JSON Schemas для форм

- **[add-report.schema.ts.md](report-files/add-report.schema.ts.md)** - Схема формы создания отчёта
- **[update-report.schema.ts.md](report-files/update-report.schema.ts.md)** - Схема формы редактирования
- **[delete-report.schema.ts.md](report-files/delete-report.schema.ts.md)** - Схема подтверждения удаления

### Компоненты - List

- **[list.component.ts.md](report-files/list.component.ts.md)** - Компонент списка с сортировкой
- **[list.component.html.md](report-files/list.component.html.md)** - Шаблон Material Table

### Компоненты - Detail

- **[detail.component.ts.md](report-files/detail.component.ts.md)** - Детальный просмотр с трансформацией данных
- **[detail.component.html.md](report-files/detail.component.html.md)** - Шаблон с expansion panels

### Компоненты - Wizard и Editor

- **[wizard.component.ts.md](report-files/wizard.component.ts.md)** - Многошаговый мастер создания
- **[editor.component.ts.md](report-files/editor.component.ts.md)** - Редактор отчётов

### JSON данные

- **[demo.json.md](report-files/demo.json.md)** - Предзагруженные демо-данные

Каждый файл содержит:
- Расположение и назначение
- Размер и структура
- Полный код с подробными объяснениями
- Ключевые паттерны и принципы
- Примеры использования
- Связь с другими компонентами

## Функциональность модуля отчетов

Модуль отчетов предоставляет полный функционал для работы с отчетами анализа поведения:

### CRUD операции

- **Создание отчетов** - многошаговый wizard с выбором интервью и настройкой паттернов
- **Просмотр списка** - сортируемая таблица с фильтрацией по статусу
- **Детальный просмотр** - полная информация с результатами анализа
- **Редактирование** - изменение базовой информации и параметров
- **Удаление** - с подтверждением и проверкой прав

### Анализ поведения

- **Аффилиативное поведение** - детекция позитивных поведенческих реакций
- **Агонистическое поведение** - детекция негативных/конфликтных реакций
- **Мимические признаки** - Action Units (FACS), эмоции
- **Позные признаки** - скелет, углы головы, bounding boxes
- **Жестовые признаки** - категории жестов
- **Речевые и лексические признаки** - просодия, темп, тональность

### Сравнение результатов

- **AI результаты** - автоматический анализ нейросетью
- **Human результаты** - верификация профайлером
- **Comparison метрики** - false positives, true positives, точность
- **Резюме сравнения** - текстовое описание расхождений

### Типы отчетов

- **Single** - анализ одного интервью
- **Dataset** - агрегированный анализ нескольких интервью

### Статусы отчета

```
pending → processing → ready
                    ↘ failed
```

- **pending** - ожидает обработки
- **processing** - в процессе анализа
- **ready** - готов к просмотру
- **failed** - ошибка при обработке

## Ключевые концепции

### Универсальная структура Item

Базовая сущность с рекурсивным полем `items`:
- Может быть массивом Item[] (для коллекций)
- Может быть специфичным объектом (для отчетов - ReportData)
- Расширяемая через additionalProperties
- Соответствует Python Entity из исходной задачи

### Наследование и переопределение

- JSON Schema: `allOf` для объединения схем
- TypeScript: `extends` для наследования интерфейсов
- Переопределение полей более специфичными типами
- Разрешение ссылок через $ref

### Реактивность и состояние

- Observable для асинхронных операций
- BehaviorSubject для хранения и распространения состояния
- Автоматическое обновление UI при изменении данных
- Immutability для предсказуемости

### Трехуровневая архитектура

```
Component → DataService → ApiService/DemoService → Backend/localStorage
```

- Фасад скрывает источник данных
- Автоматический Fallback на Demo
- Единообразный интерфейс

## Используемые технологии

- **Angular 14+** - standalone компоненты
- **TypeScript** - строгая типизация
- **RxJS** - реактивное программирование
- **Angular Material** - UI компоненты
- **JSON Schema Draft-07** - валидация данных
- **localStorage** - клиентская персистентность

## Применение документации

### Для разработчиков

- Понимание архитектуры системы
- Добавление новых сущностей по аналогии с Report
- Расширение существующих моделей
- Отладка и troubleshooting

### Для обучения

- Примеры TypeScript и Angular паттернов
- Реактивное программирование на практике
- JSON Schema и валидация
- Архитектурные решения

### Для документирования

- Шаблон для других модулей
- Референс при code review
- Онбординг новых членов команды

## Структура проекта

```
webapp/angular-env/src/app/
├── schemas/                    # JSON Schema определения
│   ├── schema.json            # Базовая схема Item/MetaBase
│   └── report-schema.json     # Схема отчетов
├── models/                    # TypeScript интерфейсы
│   ├── model.ts               # Базовые интерфейсы
│   └── report.model.ts        # Интерфейсы отчетов
├── services/                  # Общие сервисы
│   └── schema-resolver.ts     # Разрешение $ref
└── pages/
    └── report/                # Модуль отчетов
        ├── data.service.ts    # Фасад
        ├── api.service.ts     # HTTP API
        ├── demo.service.ts    # Demo данные
        ├── json-schemas/      # Схемы форм
        ├── list/              # Компонент списка
        ├── detail/            # Компонент просмотра
        └── wizard/            # Компонент создания
```

## Следующие шаги

1. Применить аналогичную структуру к другим модулям (интервью, лаборатории)
2. Добавить API интеграцию
3. Расширить coverage тестами
4. Документировать остальные модули по той же структуре

## Контакты и поддержка

Документация создана: 30 октября 2025
Версия: 1.0
Статус: Завершено

---

**Примечание:** Вся документация написана с подробными объяснениями синтаксиса и логики для полного понимания кодовой базы.
