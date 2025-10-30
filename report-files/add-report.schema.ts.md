# Документация: add-report.schema.ts

## Расположение файла

```
src/app/pages/report/json-schemas/add-report.schema.ts
```

## Назначение

`add-report.schema.ts` - JSON Schema для формы создания нового отчёта. Используется компонентом WizardComponent для построения динамической формы на первом шаге мастера создания отчёта.

## Размер и структура

- **Размер:** 45 строк
- **Тип:** TypeScript модуль с экспортируемым объектом JSON Schema
- **Использование:** Form generation, validation
- **Связь:** WizardComponent, report-schema.json, schema-resolver

## Архитектурная роль

Этот файл реализует паттерн **Schema-Driven UI** - форма строится автоматически на основе схемы данных:

1. **Декларативное описание** - поля формы описаны в JSON
2. **Валидация** - правила валидации встроены в схему
3. **Переиспользование** - наследует определения из базовой схемы
4. **Расширяемость** - легко добавлять новые поля

## Полный код с объяснениями

### Импорты

```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';
```

**Объяснение:**
- `reportSchemaJson` - базовая JSON Schema с определениями Report и Item
- `resolveRef` - утилита для разрешения $ref ссылок в JSON Schema
- Позволяет переиспользовать определения вместо дублирования

### Извлечение определений из базовой схемы

```typescript
const reportDef = reportSchemaJson.definitions.Report.allOf[1]!.properties!;
const ref = reportSchemaJson.definitions.Report.allOf[0]!.$ref!;
const baseProps = resolveRef(ref + '/properties')!;
```

**Разбор структуры:**

1. **reportDef** - специфичные свойства Report:
   ```typescript
   reportSchemaJson.definitions.Report.allOf[1]!.properties!
   ```

   Структура `report-schema.json`:
   ```json
   {
     "definitions": {
       "Report": {
         "allOf": [
           { "$ref": "#/definitions/Item" },  // [0] - базовые свойства
           {                                   // [1] - специфичные
             "properties": {
               "type": { "enum": ["report"] },
               "subtype": { "enum": ["single", "dataset"] },
               "status": { "enum": ["pending", "processing", "ready", "failed"] },
               "enabled": { "type": "boolean" }
             }
           }
         ]
       }
     }
   }
   ```

2. **ref** - ссылка на базовое определение:
   ```typescript
   reportSchemaJson.definitions.Report.allOf[0]!.$ref!
   ```
   Результат: `"#/definitions/Item"`

3. **baseProps** - разрешённые базовые свойства:
   ```typescript
   resolveRef(ref + '/properties')
   ```
   Разрешает `"#/definitions/Item/properties"` в объект с полями: `name`, `description`, `uuid`, `id`, `meta`

**Non-null assertion operator (`!`):**
- TypeScript оператор, гарантирующий что значение не null/undefined
- Используется когда мы уверены в структуре данных
- Без него TypeScript выдаст ошибку компиляции

### Схема формы создания

```typescript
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
    },
    type: {
      ...reportDef['type'],
      default: "report",
      readOnly: true
    },
    status: {
      ...reportDef['status'],
      default: "pending",
      readOnly: true
    },
    enabled: {
      ...reportDef['enabled'],
      title: "Enabled",
      default: true
    }
  },
  required: ["name", "subtype"]
};
```

**Анализ каждого поля:**

### Поле: name

```typescript
name: {
  ...baseProps['name'],
  title: "Report Name",
  minLength: 3
}
```

**Spread operator (`...baseProps['name']`):**
- Копирует все свойства из базового определения
- Базовое определение (из Item):
  ```json
  {
    "type": "string",
    "description": "Human-readable name"
  }
  ```

**Переопределение/добавление:**
- `title: "Report Name"` - отображаемое название поля в форме
- `minLength: 3` - минимальная длина (валидация)

**Результирующий объект:**
```json
{
  "type": "string",
  "description": "Human-readable name",
  "title": "Report Name",
  "minLength": 3
}
```

**Использование в форме:**
- Создаёт `<input type="text">` с валидацией
- Показывает ошибку если длина < 3 символов
- Label: "Report Name"

### Поле: description

```typescript
description: {
  ...baseProps['description'],
  title: "Description"
}
```

**Объяснение:**
- Наследует определение из Item (type: string, multiline)
- Добавляет title для отображения
- Опциональное поле (не в `required`)

**Использование в форме:**
- Создаёт `<textarea>` для многострочного ввода
- Необязательное поле

### Поле: subtype

```typescript
subtype: {
  ...reportDef['subtype'],
  type: "select",
  title: "Report Type",
  default: "single"
}
```

**Базовое определение (из Report):**
```json
{
  "enum": ["single", "dataset"]
}
```

**После spread и переопределения:**
```json
{
  "enum": ["single", "dataset"],
  "type": "select",
  "title": "Report Type",
  "default": "single"
}
```

**Объяснение:**
- `enum` - ограниченный набор значений
- `type: "select"` - кастомное свойство для form builder (создать dropdown)
- `default: "single"` - значение по умолчанию

**Использование в форме:**
- Создаёт `<select>`:
  ```html
  <select formControlName="subtype">
    <option value="single">Single Interview</option>
    <option value="dataset">Dataset (Multiple Interviews)</option>
  </select>
  ```
- Предвыбрано "single"

### Поле: type

```typescript
type: {
  ...reportDef['type'],
  default: "report",
  readOnly: true
}
```

**Базовое определение:**
```json
{
  "enum": ["report"]
}
```

**После добавления свойств:**
```json
{
  "enum": ["report"],
  "default": "report",
  "readOnly": true
}
```

**Объяснение:**
- `default: "report"` - всегда "report" для этой сущности
- `readOnly: true` - пользователь не может изменить
- Поле не обязательно (не в required) - заполняется автоматически

**Использование в форме:**
- Может быть скрыто или показано как disabled input
- Автоматически устанавливается при создании

### Поле: status

```typescript
status: {
  ...reportDef['status'],
  default: "pending",
  readOnly: true
}
```

**Базовое определение:**
```json
{
  "enum": ["pending", "processing", "ready", "failed"]
}
```

**После добавления:**
```json
{
  "enum": ["pending", "processing", "ready", "failed"],
  "default": "pending",
  "readOnly": true
}
```

**Объяснение:**
- `default: "pending"` - новый отчёт всегда в статусе "pending"
- `readOnly: true` - пользователь не может выбрать статус при создании
- Статус изменяется программно по мере выполнения

**Lifecycle статусов:**
```
pending → processing → ready
                    ↘ failed
```

### Поле: enabled

```typescript
enabled: {
  ...reportDef['enabled'],
  title: "Enabled",
  default: true
}
```

**Базовое определение:**
```json
{
  "type": "boolean"
}
```

**После добавления:**
```json
{
  "type": "boolean",
  "title": "Enabled",
  "default": true
}
```

**Объяснение:**
- Флаг активности отчёта
- По умолчанию true (отчёт активен)
- Пользователь может изменить

**Использование в форме:**
- Создаёт checkbox: `<input type="checkbox" formControlName="enabled" checked>`

### Required fields

```typescript
required: ["name", "subtype"]
```

**Объяснение:**
- `name` - обязательно (идентификация отчёта)
- `subtype` - обязательно (определяет тип: single или dataset)
- Остальные поля либо необязательны, либо имеют значения по умолчанию

**Валидация:**
- Форма не может быть отправлена без заполнения обязательных полей
- Angular Reactive Forms автоматически добавит Validators.required

## Использование в компоненте

### WizardComponent использует эту схему:

```typescript
import { addReportSchema } from '../json-schemas/add-report.schema';

export class WizardComponent implements OnInit {
  basicInfoForm: FormGroup;

  ngOnInit() {
    this.basicInfoForm = this.buildFormFromSchema(addReportSchema);
  }

  buildFormFromSchema(schema: any): FormGroup {
    const group: any = {};

    for (const key in schema.properties) {
      const prop = schema.properties[key];
      const validators = [];

      if (schema.required?.includes(key)) {
        validators.push(Validators.required);
      }

      if (prop.minLength) {
        validators.push(Validators.minLength(prop.minLength));
      }

      const value = prop.default ?? null;
      group[key] = [value, validators];
    }

    return this.fb.group(group);
  }
}
```

### Результирующая форма:

```typescript
this.basicInfoForm = this.fb.group({
  name: ['', [Validators.required, Validators.minLength(3)]],
  description: [''],
  subtype: ['single', [Validators.required]],
  type: ['report'],
  status: ['pending'],
  enabled: [true]
});
```

## JSON Schema спецификация

Этот файл следует стандарту **JSON Schema Draft-07**.

### Основные концепции:

**1. type** - тип данных:
```json
{ "type": "string" }
{ "type": "boolean" }
{ "type": "number" }
{ "type": "object" }
{ "type": "array" }
```

**2. enum** - ограниченный набор значений:
```json
{ "enum": ["single", "dataset"] }
```

**3. default** - значение по умолчанию:
```json
{ "default": "pending" }
```

**4. required** - обязательные поля:
```json
{ "required": ["name", "subtype"] }
```

**5. minLength/maxLength** - ограничения длины строки:
```json
{ "minLength": 3, "maxLength": 100 }
```

**6. properties** - свойства объекта:
```json
{
  "properties": {
    "name": { "type": "string" }
  }
}
```

## Кастомные расширения для form builder

Эта схема использует нестандартные свойства для управления UI:

**1. title** - отображаемое название поля:
```json
{ "title": "Report Name" }
```
Используется как label в форме

**2. type: "select"** - подсказка form builder создать dropdown:
```json
{ "type": "select", "enum": ["value1", "value2"] }
```

**3. readOnly** - поле только для чтения:
```json
{ "readOnly": true }
```
Form builder создаёт disabled input

## Паттерн переиспользования через spread

```typescript
name: {
  ...baseProps['name'],  // Наследуем базовое определение
  title: "Report Name",   // Переопределяем/добавляем свойства
  minLength: 3
}
```

**Преимущества:**
- DRY (Don't Repeat Yourself) - нет дублирования
- Единый источник истины (базовая схема)
- Лёгкое переопределение под конкретную форму
- TypeScript type safety

## Связь с другими файлами

```
report-schema.json (базовая схема)
       ↓
schema-resolver.ts (разрешение $ref)
       ↓
add-report.schema.ts (схема формы создания)
       ↓
wizard.component.ts (построение формы)
       ↓
wizard.component.html (отображение формы)
```

## Отличия от update и delete схем

### add-report.schema.ts:
- Все основные поля для создания
- `type`, `status` - readOnly (автоматически)
- `subtype` - обязательно (определяет тип отчёта)
- `enabled` - опционально (по умолчанию true)

### update-report.schema.ts:
- Только редактируемые поля
- `status` - editable (можно изменить)
- Нет `type` и `subtype` (не меняются)

### delete-report.schema.ts:
- Только информационные поля
- `name`, `id` - для подтверждения удаления
- Все поля readOnly

## Валидация и ошибки

### Примеры ошибок валидации:

**1. name слишком короткий:**
```typescript
if (form.get('name').hasError('minlength')) {
  error = 'Name must be at least 3 characters';
}
```

**2. name не заполнен:**
```typescript
if (form.get('name').hasError('required')) {
  error = 'Name is required';
}
```

**3. subtype не выбран:**
```typescript
if (form.get('subtype').hasError('required')) {
  error = 'Please select report type';
}
```

## Пример данных после заполнения формы

```json
{
  "name": "Quarterly Behavior Analysis",
  "description": "Analysis of behavior patterns for Q4 2025",
  "subtype": "dataset",
  "type": "report",
  "status": "pending",
  "enabled": true
}
```

Эти данные передаются в `ReportDataService.create()` для создания нового отчёта.

## Заключение

`add-report.schema.ts` - это декларативное определение формы создания отчёта, которое:

- Переиспользует определения из базовой схемы
- Обеспечивает валидацию на уровне схемы
- Упрощает построение динамических форм
- Документирует структуру данных
- Следует принципу DRY

Это важная часть schema-driven архитектуры приложения, обеспечивающая консистентность данных и UI.
