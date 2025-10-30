# Документация: update-report.schema.ts

## Расположение файла

```
src/app/pages/report/json-schemas/update-report.schema.ts
```

## Назначение

`update-report.schema.ts` - JSON Schema для формы редактирования существующего отчёта. Используется компонентом EditorComponent для построения формы с редактируемыми полями отчёта.

## Размер и структура

- **Размер:** 33 строки
- **Тип:** TypeScript модуль с экспортируемым объектом JSON Schema
- **Использование:** Form generation для редактирования
- **Связь:** EditorComponent, report-schema.json, schema-resolver

## Отличия от add-report.schema

### add-report.schema (создание):
- Включает все поля для инициализации
- `type`, `status`, `subtype` - с дефолтными значениями
- Фокус на начальной настройке

### update-report.schema (редактирование):
- Только редактируемые поля
- `status` - можно изменить вручную
- Нет `type`, `subtype` - они неизменяемы
- Фокус на изменении существующих данных

## Полный код с объяснениями

### Импорты

```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';
```

**Объяснение:**
- Те же импорты что и в add-report.schema
- Переиспользуем базовые определения

### Извлечение определений

```typescript
const reportDef = reportSchemaJson.definitions.Report.allOf[1]!.properties!;
const ref = reportSchemaJson.definitions.Report.allOf[0]!.$ref!;
const baseProps = resolveRef(ref + '/properties')!;
```

**Логика:**
- `reportDef` - специфичные свойства Report (status, type, subtype, enabled)
- `baseProps` - базовые свойства из Item (name, description, uuid, id, meta)
- Разрешение через `resolveRef()` для получения полных определений

### Схема формы редактирования

```typescript
export const updateReportSchema = {
  title: "Update Report",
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
    status: {
      ...reportDef['status'],
      type: "select",
      title: "Status"
    },
    enabled: {
      ...reportDef['enabled'],
      title: "Enabled"
    }
  },
  required: ["name"]
};
```

**Анализ структуры:**

## Поля схемы

### Поле: name

```typescript
name: {
  ...baseProps['name'],
  title: "Report Name",
  minLength: 3
}
```

**Базовое определение (из Item):**
```json
{
  "type": "string",
  "description": "Human-readable name"
}
```

**После переопределения:**
```json
{
  "type": "string",
  "description": "Human-readable name",
  "title": "Report Name",
  "minLength": 3
}
```

**Объяснение:**
- Обязательное поле (в `required`)
- Минимальная длина 3 символа
- Пользователь может изменить название существующего отчёта

**Использование:**
```typescript
// Форма инициализируется с текущим значением:
this.form.patchValue({
  name: currentReport.name
});
```

### Поле: description

```typescript
description: {
  ...baseProps['description'],
  title: "Description"
}
```

**Объяснение:**
- Опциональное поле (не в `required`)
- Multiline text (обычно textarea)
- Может быть пустым

**Использование в форме:**
```html
<textarea
  formControlName="description"
  placeholder="Enter report description">
</textarea>
```

### Поле: status

```typescript
status: {
  ...reportDef['status'],
  type: "select",
  title: "Status"
}
```

**Базовое определение (из Report):**
```json
{
  "enum": ["pending", "processing", "ready", "failed"]
}
```

**После переопределения:**
```json
{
  "enum": ["pending", "processing", "ready", "failed"],
  "type": "select",
  "title": "Status"
}
```

**Ключевое отличие от add-report.schema:**
- В add-report: `readOnly: true, default: "pending"`
- В update-report: **editable** - пользователь может изменить

**Почему можно редактировать status?**
- Администратор может вручную изменить статус
- Например, сбросить "failed" → "pending" для повтора
- Или установить "ready" вручную без обработки

**Использование в форме:**
```html
<mat-select formControlName="status">
  <mat-option value="pending">Pending</mat-option>
  <mat-option value="processing">Processing</mat-option>
  <mat-option value="ready">Ready</mat-option>
  <mat-option value="failed">Failed</mat-option>
</mat-select>
```

**Lifecycle управление:**
```typescript
// Пользователь может вручную:
form.patchValue({ status: 'pending' }); // Сбросить на pending
form.patchValue({ status: 'ready' });   // Пометить как готовый
```

### Поле: enabled

```typescript
enabled: {
  ...reportDef['enabled'],
  title: "Enabled"
}
```

**Базовое определение:**
```json
{
  "type": "boolean"
}
```

**После переопределения:**
```json
{
  "type": "boolean",
  "title": "Enabled"
}
```

**Объяснение:**
- Флаг активности отчёта
- Checkbox в форме
- Отключённые отчёты могут быть скрыты из списка

**Использование:**
```html
<mat-checkbox formControlName="enabled">
  Enabled
</mat-checkbox>
```

**Применение:**
```typescript
// Деактивировать отчёт:
form.patchValue({ enabled: false });

// В списке:
const activeReports = reports.filter(r => r.enabled);
```

### Required fields

```typescript
required: ["name"]
```

**Объяснение:**
- Только `name` обязательно
- Остальные поля опциональны

**Почему только name?**
- `name` - идентифицирует отчёт для пользователя
- `description`, `status`, `enabled` - могут быть изменены или пусты

## Отсутствующие поля (по сравнению с add-report)

### Не включены в update-report.schema:

**1. type:**
```typescript
// Отсутствует в update-report
type: { default: "report", readOnly: true }
```
**Причина:** Тип сущности неизменяем (всегда "report")

**2. subtype:**
```typescript
// Отсутствует в update-report
subtype: { enum: ["single", "dataset"], default: "single" }
```
**Причина:**
- Тип отчёта (single/dataset) определяется при создании
- Изменение subtype после создания может нарушить данные
- Нельзя превратить single-отчёт в dataset без пересоздания

**3. uuid, id:**
```typescript
// Не включены в форму
uuid: "rpt-xxx"
id: "RPT-123"
```
**Причина:** Идентификаторы неизменяемы

**4. meta:**
```typescript
// Не включены в форму
meta: {
  createdBy: "user-uuid",
  createdAt: "2025-10-30T10:00:00Z",
  updatedAt: "2025-10-30T12:00:00Z"
}
```
**Причина:** Метаданные управляются автоматически

## Использование в компоненте

### EditorComponent инициализирует форму:

```typescript
import { updateReportSchema } from '../json-schemas/update-report.schema';

export class EditorComponent implements OnInit {
  editForm: FormGroup;
  currentReport: Report;

  ngOnInit() {
    // Построение формы из схемы
    this.editForm = this.buildFormFromSchema(updateReportSchema);

    // Загрузка текущих данных отчёта
    this.loadReport(this.reportUuid).subscribe(report => {
      this.currentReport = report;

      // Заполнение формы текущими значениями
      this.editForm.patchValue({
        name: report.name,
        description: report.description,
        status: report.status,
        enabled: report.enabled ?? true
      });
    });
  }

  onSubmit() {
    if (this.editForm.valid) {
      // Мерджим изменения с текущим отчётом
      const updated: Report = {
        ...this.currentReport,
        ...this.editForm.value,
        meta: {
          ...this.currentReport.meta,
          updatedAt: new Date().toISOString()
        }
      };

      this.dataService.update(updated).subscribe(() => {
        this.router.navigate(['/report', updated.uuid]);
      });
    }
  }
}
```

### Пример изменения:

**До:**
```json
{
  "uuid": "rpt-123",
  "name": "Q4 Analysis",
  "description": "Quarterly report",
  "status": "pending",
  "enabled": true,
  "subtype": "dataset",
  "type": "report"
}
```

**Пользователь изменяет форму:**
```typescript
form.patchValue({
  name: "Q4 2025 Behavior Analysis",
  description: "Updated quarterly report with new data",
  status: "ready",
  enabled: true
});
```

**После сохранения:**
```json
{
  "uuid": "rpt-123",
  "name": "Q4 2025 Behavior Analysis",
  "description": "Updated quarterly report with new data",
  "status": "ready",
  "enabled": true,
  "subtype": "dataset",     // Неизменяемо
  "type": "report",         // Неизменяемо
  "meta": {
    "createdAt": "2025-10-01T10:00:00Z",
    "updatedAt": "2025-10-30T15:30:00Z"  // Обновлено
  }
}
```

## Валидация

### Правила валидации:

**1. name - обязательно:**
```typescript
Validators.required
```

**2. name - минимальная длина 3:**
```typescript
Validators.minLength(3)
```

**3. status - должен быть из enum:**
```typescript
// Angular Material select автоматически ограничивает выбор
<mat-option value="pending">...</mat-option>
<mat-option value="processing">...</mat-option>
<mat-option value="ready">...</mat-option>
<mat-option value="failed">...</mat-option>
```

### Обработка ошибок в форме:

```typescript
// В компоненте:
get nameError(): string {
  const control = this.editForm.get('name');

  if (control?.hasError('required')) {
    return 'Name is required';
  }

  if (control?.hasError('minlength')) {
    return 'Name must be at least 3 characters';
  }

  return '';
}
```

```html
<!-- В шаблоне: -->
<mat-form-field>
  <input matInput formControlName="name" placeholder="Report Name">
  <mat-error *ngIf="nameError">{{ nameError }}</mat-error>
</mat-form-field>
```

## Сценарии использования

### 1. Переименование отчёта

```typescript
form.patchValue({
  name: "New Report Name"
});
onSubmit();
```

### 2. Изменение статуса вручную

```typescript
// Администратор помечает отчёт как готовый:
form.patchValue({
  status: "ready"
});
onSubmit();
```

### 3. Деактивация отчёта

```typescript
// Скрыть отчёт из активного списка:
form.patchValue({
  enabled: false
});
onSubmit();
```

### 4. Добавление/обновление описания

```typescript
form.patchValue({
  description: "Updated description with more details"
});
onSubmit();
```

## Связь с другими схемами

```
┌─────────────────────────────────────────┐
│      report-schema.json (базовая)       │
│  - Item (base)                          │
│  - Report (extends Item)                │
└─────────────────┬───────────────────────┘
                  │
        ┌─────────┴──────────┐
        │                    │
        ▼                    ▼
┌───────────────┐    ┌───────────────────┐
│ add-report    │    │ update-report     │
│ - Создание    │    │ - Редактирование  │
│ - Все поля    │    │ - Только editable │
│ - Defaults    │    │ - status editable │
└───────────────┘    └───────────────────┘
```

## Immutability принципы

### Неизменяемые поля (не в схеме):

**uuid** - глобальный идентификатор:
```typescript
// NEVER:
report.uuid = 'new-uuid'; // ❌

// Всегда сохраняется оригинальный uuid
```

**id** - внутренний идентификатор:
```typescript
// NEVER:
report.id = 'RPT-999'; // ❌
```

**type** - тип сущности:
```typescript
// NEVER:
report.type = 'interview'; // ❌
// Всегда "report"
```

**subtype** - тип отчёта:
```typescript
// NEVER:
report.subtype = 'dataset'; // ❌ (если был 'single')
// Определяется при создании
```

**createdAt, createdBy** - метаданные создания:
```typescript
// NEVER:
report.meta.createdAt = new Date(); // ❌
// Устанавливается один раз при создании
```

## Лучшие практики

### 1. Всегда проверяйте валидность перед сохранением:

```typescript
onSubmit() {
  if (!this.editForm.valid) {
    this.editForm.markAllAsTouched();
    return;
  }

  // Продолжаем сохранение...
}
```

### 2. Мерджите изменения с текущим объектом:

```typescript
const updated: Report = {
  ...this.currentReport,      // Сохраняем неизменяемые поля
  ...this.editForm.value,     // Применяем изменения
  meta: {
    ...this.currentReport.meta,
    updatedAt: new Date().toISOString()
  }
};
```

### 3. Обновляйте meta.updatedAt:

```typescript
meta: {
  ...this.currentReport.meta,
  updatedAt: new Date().toISOString(),
  updatedBy: this.authService.getCurrentUserId()
}
```

### 4. Показывайте feedback пользователю:

```typescript
this.dataService.update(updated).subscribe({
  next: () => {
    this.snackBar.open('Report updated successfully', 'Close', {
      duration: 3000
    });
    this.router.navigate(['/report', updated.uuid]);
  },
  error: (err) => {
    this.snackBar.open('Failed to update report', 'Close', {
      duration: 5000
    });
    console.error('Update failed:', err);
  }
});
```

## Заключение

`update-report.schema.ts` - это целенаправленная схема для редактирования существующих отчётов, которая:

- Включает только редактируемые поля
- Позволяет изменение `status` вручную
- Защищает неизменяемые поля (`type`, `subtype`, `uuid`, `id`)
- Обеспечивает валидацию изменений
- Упрощает построение форм редактирования

Это важная часть CRUD функциональности приложения, обеспечивающая безопасное и контролируемое редактирование данных отчётов.
