# Документация по JSON схемам

## Обзор

В приложении используется JSON Schema Draft-07 для валидации и описания структуры данных. Схемы находятся в `/src/app/schemas/` и организованы по принципу наследования.

## Базовая схема: schema.json

Файл: `/src/app/schemas/schema.json`

### Назначение

Определяет универсальную базовую структуру `Item` и `MetaBase`, от которой наследуются все специфичные сущности приложения (отчеты, интервью, лаборатории и т.д.).

### Структура файла

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Base Schema",
  "definitions": { ... }
}
```

**Ключевые элементы:**

- `$schema` - указывает версию спецификации JSON Schema (draft-07)
- `title` - человекочитаемое название схемы
- `definitions` - объект с определениями переиспользуемых типов

### MetaBase - метаданные сущности

```json
"MetaBase": {
  "type": "object",
  "properties": {
    "owner": {
      "type": "string"
    },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    },
    "modifiedAt": {
      "type": "string",
      "format": "date-time"
    }
  },
  "required": ["createdAt"],
  "additionalProperties": true
}
```

**Логика:**

MetaBase содержит структурированные метаданные о сущности:
- `owner` - владелец записи (опционально)
- `createdAt` - дата создания (обязательно)
- `modifiedAt` - дата последнего изменения (опционально)

**Ключевые особенности:**

1. `"additionalProperties": true` - позволяет добавлять произвольные поля к метаданным
   - Например: `fs: true`, `storage_path: "..."`, `db: false` и т.д.
   - Это обеспечивает расширяемость без изменения базовой схемы

2. `"format": "date-time"` - указывает, что строка должна соответствовать ISO 8601
   - Пример: `"2025-10-30T10:00:00Z"`

3. Только `createdAt` обязательно в `required` - минимальные требования для валидации

### Item - универсальная базовая сущность

```json
"Item": {
  "type": "object",
  "properties": {
    "uuid": { "type": "string" },
    "id": { "type": "string" },
    "name": { "type": "string" },
    "description": { "type": "string" },
    "type": { "type": "string" },
    "subtype": { "type": "string" },
    "status": { "type": "string" },
    "items": {
      "oneOf": [
        {
          "type": "array",
          "items": { "$ref": "#/definitions/Item" }
        },
        {
          "type": "object"
        }
      ]
    },
    "meta": { "$ref": "#/definitions/MetaBase" }
  },
  "required": ["uuid", "id", "name", "type", "subtype", "status"],
  "additionalProperties": true
}
```

**Логика структуры:**

Item - это универсальный контейнер для любой сущности в системе. Каждая сущность имеет:

1. **Идентификаторы:**
   - `uuid` - уникальный идентификатор в формате UUID v4
   - `id` - человекочитаемый идентификатор (например: "RPT-001")

2. **Базовые поля:**
   - `name` - название сущности
   - `description` - описание (опционально)
   - `type` - тип сущности (report, laboratory, interview, collection и т.д.)
   - `subtype` - подтип для детализации (single/dataset для report, real/virtual для laboratory)
   - `status` - состояние сущности (pending, processing, ready, failed, active и т.д.)

3. **Рекурсивное поле items:**

```json
"items": {
  "oneOf": [
    {
      "type": "array",
      "items": { "$ref": "#/definitions/Item" }
    },
    {
      "type": "object"
    }
  ]
}
```

**Синтаксис oneOf:**

`oneOf` - JSON Schema ключевое слово, означающее "должно соответствовать ОДНОЙ из указанных схем".

**Логика items:**

Поле `items` может принимать два варианта значений:

**Вариант 1: Массив Item[] (рекурсивная структура)**

```json
{
  "type": "array",
  "items": { "$ref": "#/definitions/Item" }
}
```

Используется для коллекций:
- `$ref` - JSON Schema ссылка на определение в текущем документе
- `#/definitions/Item` - путь к определению Item
- Создает рекурсивную структуру: Item может содержать массив других Item

Пример использования:
```json
{
  "uuid": "...",
  "id": "projects",
  "type": "collection",
  "items": [
    {
      "uuid": "...",
      "id": "project-001",
      "type": "project",
      "items": [...]
    }
  ]
}
```

**Вариант 2: Объект (специфичная структура)**

```json
{
  "type": "object"
}
```

Используется для сущностей с кастомной структурой данных:
- Например, для Report: `items` содержит `ReportData` с полями reportType, interviewUuids, analysis и т.д.

Пример использования:
```json
{
  "uuid": "...",
  "id": "RPT-001",
  "type": "report",
  "items": {
    "reportType": "single",
    "interviewUuids": ["..."],
    "stage": "ready",
    "analysis": { ... }
  }
}
```

4. **Метаданные:**

```json
"meta": { "$ref": "#/definitions/MetaBase" }
```

Ссылка на определение MetaBase - структурированные метаданные.

5. **Расширяемость:**

```json
"additionalProperties": true
```

Позволяет добавлять любые дополнительные поля к Item без изменения схемы.

Пример:
```json
{
  "uuid": "...",
  "name": "Report",
  "type": "report",
  "enabled": true,
  "customField": "value"
}
```

### ItemList - список сущностей

```json
"ItemList": {
  "type": "object",
  "properties": {
    "units": {
      "type": "array",
      "items": { "$ref": "#/definitions/Item" }
    }
  },
  "required": ["units"]
}
```

**Логика:**

ItemList - обертка для массива Item, используется в demo.json файлах.

Структура:
```json
{
  "units": [
    { "uuid": "...", "id": "...", ... },
    { "uuid": "...", "id": "...", ... }
  ]
}
```

## Схема отчетов: report-schema.json

Файл: `/src/app/schemas/report-schema.json`

### Назначение

Определяет специфичную структуру для отчетов, наследуясь от базовой схемы Item.

### ReportData - данные отчета

```json
"ReportData": {
  "type": "object",
  "properties": {
    "reportType": {
      "type": "string",
      "enum": ["single", "dataset"]
    },
    "interviewUuids": {
      "type": "array",
      "items": { "type": "string" }
    },
    "stage": {
      "type": "string",
      "enum": ["pending", "processing", "ready", "failed"]
    },
    "behaviorPatterns": {
      "type": "object"
    },
    "analysis": {
      "type": "object"
    },
    "taskId": { "type": "string" },
    "createdAt": {
      "type": "string",
      "format": "date-time"
    },
    "completedAt": {
      "type": "string",
      "format": "date-time"
    },
    "generationDuration": {
      "type": "number"
    }
  },
  "required": ["reportType", "interviewUuids", "stage", "behaviorPatterns", "createdAt"]
}
```

**Логика полей:**

1. **reportType** - тип отчета:
   - `"single"` - отчет по одному интервью
   - `"dataset"` - отчет по набору интервью
   - `enum` ограничивает допустимые значения

2. **interviewUuids** - массив UUID интервью:
   - Для single: один элемент
   - Для dataset: несколько элементов
   - Связывает отчет с исходными данными

3. **stage** - стадия обработки:
   - `"pending"` - ожидает обработки
   - `"processing"` - обрабатывается
   - `"ready"` - готов
   - `"failed"` - ошибка

4. **behaviorPatterns** - паттерны поведения для анализа:
   - Объект с настройками для аффилиативного и агонистического поведения
   - Содержит mimicFeatures, gestureFeatures, poseFeatures и т.д.

5. **analysis** - результаты анализа:
   - Заполняется после обработки
   - Содержит aiResults, humanResults, comparison

6. **Временные метрики:**
   - `createdAt` - время создания отчета
   - `completedAt` - время завершения обработки
   - `generationDuration` - длительность генерации в секундах

### Report - полная структура отчета

```json
"Report": {
  "allOf": [
    {
      "$ref": "schema.json#/definitions/Item"
    },
    {
      "type": "object",
      "properties": {
        "type": {
          "type": "string",
          "const": "report"
        },
        "subtype": {
          "type": "string",
          "enum": ["single", "dataset"]
        },
        "status": {
          "type": "string",
          "enum": ["pending", "processing", "ready", "failed"]
        },
        "enabled": {
          "type": "boolean"
        },
        "items": {
          "$ref": "#/definitions/ReportData"
        }
      },
      "required": ["type", "subtype", "status", "items"]
    }
  ]
}
```

**Синтаксис allOf:**

`allOf` - JSON Schema ключевое слово, означающее "должно соответствовать ВСЕМ указанным схемам одновременно".

**Логика наследования:**

Report наследует все поля от Item и добавляет специфичные ограничения:

1. **Ссылка на базовую схему:**

```json
{
  "$ref": "schema.json#/definitions/Item"
}
```

- `schema.json#/definitions/Item` - ссылка на другой файл
- Импортирует все поля: uuid, id, name, description, type, subtype, status, items, meta

2. **Специфичные ограничения:**

```json
"type": {
  "type": "string",
  "const": "report"
}
```

`const` - фиксирует значение. Для Report поле type всегда "report".

```json
"subtype": {
  "type": "string",
  "enum": ["single", "dataset"]
}
```

Переопределяет subtype из Item, ограничивая значения для отчетов.

```json
"items": {
  "$ref": "#/definitions/ReportData"
}
```

Переопределяет items из Item, указывая что для Report items должен быть ReportData, а не массив Item[] или произвольный объект.

## Использование схем в коде

### Импорт схем в TypeScript

```typescript
import schemaJson from '../schemas/schema.json';
import reportSchemaJson from '../schemas/report-schema.json';
```

TypeScript компилятор позволяет импортировать JSON файлы напрямую.

### Разрешение ссылок ($ref)

Файл: `/src/app/services/schema-resolver.ts`

```typescript
const schemas: Record<string, any> = {
  'schema.json': schemaJson,
  'report-schema.json': reportSchemaJson
};

export function resolveRef(ref: string): any {
  if (!ref || !ref.includes('#')) {
    return null;
  }
  const [schemaFile, path] = ref.split('#');
  const schema = schemas[schemaFile];
  if (!schema) {
    console.warn(`Schema file not found: ${schemaFile}`);
    return null;
  }
  if (!path || path === '/') {
    return schema;
  }
  const parts = path.split('/').filter(p => p.length > 0);
  let result: any = schema;
  for (const part of parts) {
    if (result && typeof result === 'object' && part in result) {
      result = result[part];
    } else {
      console.warn(`Path not found in schema: ${ref}`);
      return null;
    }
  }
  return result;
}
```

**Логика работы:**

1. Принимает ссылку вида `"schema.json#/definitions/Item"`
2. Разделяет на файл (`schema.json`) и путь (`/definitions/Item`)
3. Находит файл в реестре schemas
4. Проходит по пути, разделяя его на части: `["definitions", "Item"]`
5. Возвращает найденный объект

**Использование:**

```typescript
import { resolveRef } from '../../../services/schema-resolver';

const ref = reportSchemaJson.definitions.Report.allOf[0].$ref;
const baseProps = resolveRef(ref + '/properties');
```

### Построение форм из схем

Файл: `/src/app/pages/report/json-schemas/add-report.schema.ts`

```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';

const reportDef = reportSchemaJson.definitions.Report.allOf[1].properties;
const ref = reportSchemaJson.definitions.Report.allOf[0].$ref;
const baseProps = resolveRef(ref + '/properties');

export const addReportSchema = {
  title: "Create Report",
  type: "object",
  properties: {
    name: {
      ...baseProps['name'],
      title: "Report Name",
      minLength: 3
    },
    description: {
      ...baseProps['description'],
      title: "Description"
    },
    subtype: {
      ...reportDef['subtype'],
      type: "select",
      title: "Report Type",
      default: "single"
    }
  },
  required: ["name", "subtype"]
};
```

**Логика:**

1. Получает определение Report из JSON схемы
2. Извлекает свойства из базовой схемы через resolveRef
3. Использует spread оператор `...` для копирования полей
4. Добавляет UI-специфичные поля: `title`, `minLength`, `default`
5. Создает схему для Angular форм

## Принципы организации

1. **Разделение базовой и специфичной логики:**
   - `schema.json` - универсальные определения
   - `report-schema.json` - специфика отчетов

2. **Наследование через $ref и allOf:**
   - Избегает дублирования кода
   - Обеспечивает единообразие

3. **Гибкость через oneOf и additionalProperties:**
   - oneOf позволяет items быть массивом или объектом
   - additionalProperties позволяет расширение без изменения схемы

4. **Валидация через enum и const:**
   - Ограничивает допустимые значения на уровне схемы
   - Предотвращает ошибки на ранней стадии
