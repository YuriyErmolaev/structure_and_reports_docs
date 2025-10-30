# Документация по TypeScript моделям

## Обзор

TypeScript модели определяют типы данных для приложения. Модели находятся в `/src/app/models/` и соответствуют JSON схемам, но с дополнительными типами для удобства разработки.

## Базовые модели: model.ts

Файл: `/src/app/models/model.ts`

### MetaBase - интерфейс метаданных

```typescript
export interface MetaBase {
  owner?: string;
  createdAt: string;
  modifiedAt?: string;
  [key: string]: any;
}
```

**Синтаксис:**

1. `interface` - TypeScript ключевое слово для определения типа объекта
2. `export` - делает интерфейс доступным для импорта в других файлах
3. `?` после имени поля - опциональное поле (может отсутствовать)

**Поля:**

- `owner?: string` - владелец записи (опционально)
- `createdAt: string` - дата создания (обязательно, без `?`)
- `modifiedAt?: string` - дата последнего изменения (опционально)

**Index signature:**

```typescript
[key: string]: any;
```

**Синтаксис:**
- `[key: string]` - индексная сигнатура, ключ любое строковое значение
- `: any` - значение может быть любого типа

**Логика:**

Позволяет добавлять произвольные поля к объекту:

```typescript
const meta: MetaBase = {
  createdAt: "2025-10-30T10:00:00Z",
  owner: "user",
  fs: true,
  storage_path: "/data/reports.json",
  customField: 123
};
```

Соответствует `"additionalProperties": true` в JSON Schema.

### Item - универсальная базовая сущность

```typescript
export interface Item {
  uuid: string;
  id: string;
  name: string;
  description?: string;
  type: string;
  subtype: string;
  status: string;
  items?: any;
  meta?: MetaBase;
  [key: string]: any;
}
```

**Обязательные поля:**

```typescript
uuid: string;
id: string;
name: string;
type: string;
subtype: string;
status: string;
```

Поля без `?` обязательны при создании объекта.

**Опциональные поля:**

```typescript
description?: string;
items?: any;
meta?: MetaBase;
```

Поля с `?` могут отсутствовать в объекте.

**Тип any:**

```typescript
items?: any;
```

`any` - TypeScript тип, отключает проверку типов для этого поля.

**Логика:**

- Соответствует Python `Any` из задачи
- Позволяет items быть:
  - Массивом: `Item[]`
  - Объектом: `ReportData`
  - Любой другой структурой

**Примеры:**

```typescript
// items как массив Item[]
const collection: Item = {
  uuid: "...",
  id: "projects",
  name: "Projects",
  type: "collection",
  subtype: "",
  status: "active",
  items: [
    { uuid: "...", id: "project-001", name: "Demo", type: "project", subtype: "demo", status: "active" }
  ]
};

// items как ReportData объект
const report: Item = {
  uuid: "...",
  id: "RPT-001",
  name: "Report",
  type: "report",
  subtype: "single",
  status: "ready",
  items: {
    reportType: "single",
    interviewUuids: ["..."],
    stage: "ready"
  }
};
```

**Index signature:**

```typescript
[key: string]: any;
```

Позволяет добавлять произвольные поля:

```typescript
const item: Item = {
  uuid: "...",
  id: "RPT-001",
  name: "Report",
  type: "report",
  subtype: "single",
  status: "ready",
  enabled: true,
  customProperty: "value"
};
```

### ItemList - список сущностей

```typescript
export interface ItemList {
  units: Item[];
}
```

**Синтаксис:**

- `Item[]` - массив элементов типа Item
- Квадратные скобки `[]` обозначают массив

**Использование:**

```typescript
import demoData from './demo.json';
import { ItemList } from './model';

const data = demoData as ItemList;
const items: Item[] = data.units;
```

## Модели отчетов: report.model.ts

Файл: `/src/app/models/report.model.ts`

### Импорты

```typescript
import { Item, MetaBase } from './model';
```

Импортирует базовые интерфейсы из model.ts.

### CSV Data Types - типы данных анализа

#### EmotionStats - статистика по эмоции

```typescript
export interface EmotionStats {
  mean: number;
  median: number;
  std: number;
  min: number;
  max: number;
  peaks: number[];
}
```

**Логика:**

Статистические метрики для одной эмоции:
- `mean` - среднее значение
- `median` - медиана
- `std` - стандартное отклонение
- `min` - минимум
- `max` - максимум
- `peaks: number[]` - массив фреймов с пиковыми значениями

#### EmotionTimeSeries - временной ряд эмоций

```typescript
export interface EmotionTimeSeries {
  frame: number[];
  anger: number[];
  disgust: number[];
  fear: number[];
  happiness: number[];
  sadness: number[];
  surprise: number[];
  neutral: number[];
}
```

**Логика:**

Данные для построения графиков:
- `frame` - массив номеров фреймов
- Для каждой эмоции - массив значений соответствующий фреймам

**Пример:**

```typescript
const timeSeries: EmotionTimeSeries = {
  frame: [0, 1, 2, 3],
  anger: [0.1, 0.2, 0.15, 0.3],
  happiness: [0.8, 0.7, 0.75, 0.6],
  // ...
};
```

#### EmotionSummary - сводка по эмоциям

```typescript
export interface EmotionSummary {
  [emotion: string]: EmotionStats;
}
```

**Синтаксис index signature:**

Ключ - название эмоции (строка), значение - статистика.

**Пример:**

```typescript
const summary: EmotionSummary = {
  "anger": { mean: 0.2, median: 0.15, std: 0.1, min: 0, max: 0.5, peaks: [10, 20] },
  "happiness": { mean: 0.7, median: 0.75, std: 0.15, min: 0.3, max: 0.9, peaks: [5, 15] }
};
```

#### DominantEmotion - доминирующая эмоция

```typescript
export interface DominantEmotion {
  frame: number;
  emotion: string;
  value: number;
}
```

**Логика:**

Описывает эмоцию с максимальным значением на конкретном фрейме.

#### EmotionTransition - переход между эмоциями

```typescript
export interface EmotionTransition {
  from: number;
  to: number;
  fromEmotion: string;
  toEmotion: string;
}
```

**Логика:**

Описывает смену доминирующей эмоции:
- `from` - номер фрейма начала
- `to` - номер фрейма окончания
- `fromEmotion` - начальная эмоция
- `toEmotion` - конечная эмоция

**Пример:**

```typescript
const transition: EmotionTransition = {
  from: 100,
  to: 150,
  fromEmotion: "neutral",
  toEmotion: "anger"
};
```

#### AUData - данные Action Units

```typescript
export interface AUData {
  frame: number;
  [au: string]: number;
}
```

**Логика:**

Значения Action Units (движений лица) для фрейма:
- `frame` - номер фрейма
- Динамические поля для AU01, AU02, AU04 и т.д.

**Пример:**

```typescript
const auData: AUData = {
  frame: 10,
  AU01: 0.5,
  AU02: 0.3,
  AU04: 0.8
};
```

#### HMMStateSequence - последовательность состояний HMM

```typescript
export interface HMMStateSequence {
  frames: number[];
  states: number[];
  numStates: number;
}
```

**Логика:**

Результат анализа скрытой марковской модели:
- `frames` - массив номеров фреймов
- `states` - массив состояний для каждого фрейма
- `numStates` - общее количество состояний

### Report Types - типы отчета

#### ReactionStats - статистика реакций

```typescript
export interface ReactionStats {
  reactionName: string;
  count: number;
  totalDuration: number;
  averageDuration: number;
}
```

**Логика:**

Сводная статистика для типа поведения (аффилиативное/агонистическое):
- `reactionName` - название реакции
- `count` - количество обнаружений
- `totalDuration` - общая длительность (секунды)
- `averageDuration` - средняя длительность (секунды)

#### AnalysisResults - результаты анализа

```typescript
export interface AnalysisResults {
  affiliativeBehavior: ReactionStats;
  agonisticBehavior: ReactionStats;

  emotionTimeSeries?: EmotionTimeSeries;
  emotionSummary?: EmotionSummary;
  dominantEmotions?: DominantEmotion[];
  emotionTransitions?: EmotionTransition[];
  actionUnits?: AUData[];
  hmmSequence?: HMMStateSequence;
  csvUrl?: string;
}
```

**Логика:**

Содержит результаты одного источника анализа (AI или Human):
- Обязательные поля: `affiliativeBehavior`, `agonisticBehavior`
- Опциональные данные из CSV: временные ряды, статистика, переходы

#### ComparisonResults - сравнение AI и Human

```typescript
export interface ComparisonResults {
  falsePositivesAI: number;
  falsePositivesHuman: number;
  truePositivesAIMissed: number;
  truePositivesHumanMissed: number;
  summary: string;
}
```

**Логика:**

Метрики сравнения результатов AI и профайлера:
- `falsePositivesAI` - ложные срабатывания AI
- `falsePositivesHuman` - ложные срабатывания профайлера
- `truePositivesAIMissed` - пропущенные AI, найденные профайлером
- `truePositivesHumanMissed` - пропущенные профайлером, найденные AI
- `summary` - текстовое описание

#### BehaviorPatternFeature - признак паттерна поведения

```typescript
export interface BehaviorPatternFeature {
  name: string;
  displayName: string;
  enabled: boolean;
}
```

**Логика:**

Описывает один признак для анализа:
- `name` - внутреннее имя (например: "browRaiser")
- `displayName` - отображаемое имя (например: "Поднятие брови")
- `enabled` - включен ли признак для анализа

#### BehaviorPatternCategory - категория паттернов

```typescript
export interface BehaviorPatternCategory {
  mimicFeatures?: {
    motorUnits?: BehaviorPatternFeature[];
    emotions?: BehaviorPatternFeature[];
  };
  poseFeatures?: {
    skeleton?: boolean;
    head?: { bbox?: boolean; angles?: boolean };
  };
  gestureFeatures?: {
    categories?: BehaviorPatternFeature[];
  };
  speechFeatures?: { enabled: boolean; prosody?: boolean; tempo?: boolean };
  lexicalFeatures?: { enabled: boolean; sentimentAnalysis?: boolean };
}
```

**Логика:**

Группирует признаки по типам:
- `mimicFeatures` - мимические признаки (Action Units, эмоции)
- `poseFeatures` - признаки позы (скелет, положение головы)
- `gestureFeatures` - жесты
- `speechFeatures` - характеристики речи
- `lexicalFeatures` - лексические признаки

#### BehaviorPatterns - все паттерны

```typescript
export interface BehaviorPatterns {
  affiliative?: BehaviorPatternCategory;
  agonistic?: BehaviorPatternCategory;
  [key: string]: BehaviorPatternCategory | undefined;
}
```

**Логика:**

Содержит настройки для двух типов поведения:
- `affiliative` - аффилиативное (дружелюбное)
- `agonistic` - агонистическое (конфликтное)

Index signature позволяет расширение другими категориями.

#### Type Aliases - псевдонимы типов

```typescript
export type ReportStage = 'pending' | 'processing' | 'ready' | 'failed';
export type ReportType = 'single' | 'dataset';
```

**Синтаксис type:**

- `type` - создает псевдоним типа
- `|` - union type, значение может быть одним из перечисленных

**Логика:**

Ограничивает допустимые значения на уровне TypeScript:

```typescript
const stage: ReportStage = 'ready'; // OK
const stage2: ReportStage = 'invalid'; // Ошибка компиляции
```

#### ReportData - данные отчета

```typescript
export interface ReportData {
  reportType: ReportType;
  interviewUuids: string[];
  stage: ReportStage;
  generationDuration?: number;
  behaviorPatterns: BehaviorPatterns;
  analysis?: {
    aiResults?: AnalysisResults;
    humanResults?: AnalysisResults;
    comparison?: ComparisonResults;
  };
  taskId?: string;
  createdAt: string;
  completedAt?: string;
}
```

**Логика структуры:**

1. **Основные параметры:**
   - `reportType` - тип отчета (single/dataset)
   - `interviewUuids` - массив UUID интервью
   - `stage` - стадия обработки

2. **Настройки анализа:**
   - `behaviorPatterns` - какие признаки анализировать

3. **Результаты:**
   - `analysis` - вложенный объект с результатами AI, Human и сравнением

4. **Метрики:**
   - `createdAt` - время создания
   - `completedAt` - время завершения
   - `generationDuration` - длительность генерации

**Встроенный тип объекта:**

```typescript
analysis?: {
  aiResults?: AnalysisResults;
  humanResults?: AnalysisResults;
  comparison?: ComparisonResults;
};
```

Вместо создания отдельного интерфейса, тип определен inline.

#### Report - полная структура отчета

```typescript
export interface Report extends Item {
  type: 'report';
  subtype: 'single' | 'dataset';
  status: 'pending' | 'processing' | 'ready' | 'failed';
  enabled?: boolean;
  items: ReportData;
}
```

**Синтаксис extends:**

```typescript
export interface Report extends Item
```

TypeScript наследование:
- Report наследует все поля от Item
- Может переопределять типы полей более специфичными

**Переопределение полей:**

```typescript
type: 'report';
```

**Синтаксис литерального типа:**

- В Item: `type: string` (любая строка)
- В Report: `type: 'report'` (только строка "report")
- Это называется string literal type

```typescript
subtype: 'single' | 'dataset';
```

Переопределяет `subtype: string` из Item на union type двух значений.

```typescript
items: ReportData;
```

Переопределяет `items?: any` из Item на конкретный тип `ReportData`.

**Результат наследования:**

Report имеет все поля:

```typescript
interface Report {
  // От Item:
  uuid: string;
  id: string;
  name: string;
  description?: string;
  meta?: MetaBase;
  [key: string]: any;

  // Переопределенные:
  type: 'report';
  subtype: 'single' | 'dataset';
  status: 'pending' | 'processing' | 'ready' | 'failed';
  items: ReportData;

  // Дополнительные:
  enabled?: boolean;
}
```

#### ReportList - список отчетов

```typescript
export interface ReportList {
  units: Report[];
}
```

**Логика:**

Типизированная версия ItemList для отчетов. Гарантирует, что все элементы массива - Report.

## Соответствие схемам и моделям

| JSON Schema | TypeScript | Описание |
|-------------|------------|----------|
| `"type": "string"` | `field: string` | Строковое поле |
| `"type": "number"` | `field: number` | Числовое поле |
| `"type": "boolean"` | `field: boolean` | Логическое поле |
| `"type": "array"` | `field: Type[]` | Массив |
| `"type": "object"` | `field: Interface` | Объект |
| Поле без required | `field?: Type` | Опциональное поле |
| `"enum": ["a", "b"]` | `field: 'a' \| 'b'` | Union type |
| `"const": "value"` | `field: 'value'` | Literal type |
| `"additionalProperties": true` | `[key: string]: any` | Index signature |
| `"$ref": "#/defs/Item"` | `extends Item` | Наследование |
| `"allOf": [...]` | `extends A, B` | Множественное наследование |
| `"oneOf": [...]` | `Type1 \| Type2` | Union type |

## Использование в коде

### Создание объекта

```typescript
import { Report, ReportData } from './models/report.model';

const reportData: ReportData = {
  reportType: 'single',
  interviewUuids: ['uuid-1'],
  stage: 'pending',
  behaviorPatterns: {
    affiliative: {
      mimicFeatures: {
        emotions: [
          { name: 'joy', displayName: 'Радость', enabled: true }
        ]
      }
    }
  },
  createdAt: new Date().toISOString()
};

const report: Report = {
  uuid: crypto.randomUUID(),
  id: 'RPT-001',
  name: 'Test Report',
  type: 'report',
  subtype: 'single',
  status: 'pending',
  items: reportData
};
```

### Type guards

```typescript
function isReport(item: Item): item is Report {
  return item.type === 'report';
}

const item: Item = getItem();
if (isReport(item)) {
  // TypeScript знает что item это Report
  console.log(item.items.reportType);
}
```

### Partial и Required

```typescript
// Все поля опциональные
const update: Partial<Report> = {
  status: 'ready'
};

// Все поля обязательные
const full: Required<ReportData> = {
  reportType: 'single',
  interviewUuids: ['...'],
  stage: 'ready',
  generationDuration: 3245,
  behaviorPatterns: {...},
  analysis: {...},
  taskId: '...',
  createdAt: '...',
  completedAt: '...'
};
```

### Pick и Omit

```typescript
// Выбрать только указанные поля
type ReportSummary = Pick<Report, 'uuid' | 'name' | 'status'>;

// Исключить указанные поля
type ReportWithoutItems = Omit<Report, 'items'>;
```

## Принципы организации

1. **Разделение базовых и специфичных типов:**
   - `model.ts` - универсальные Item, MetaBase
   - `report.model.ts` - специфика отчетов

2. **Наследование через extends:**
   - Избегает дублирования
   - Обеспечивает единообразие

3. **Гибкость через any и union types:**
   - `any` для items - максимальная гибкость
   - Union types для ограничения конкретных значений

4. **Index signatures для расширяемости:**
   - `[key: string]: any` позволяет дополнительные поля

5. **Type aliases для читаемости:**
   - `ReportStage` вместо `'pending' | 'processing' | 'ready' | 'failed'`
