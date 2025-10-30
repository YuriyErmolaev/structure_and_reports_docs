# Документация: delete-report.schema.ts

## Расположение файла

```
src/app/pages/report/json-schemas/delete-report.schema.ts
```

## Назначение

`delete-report.schema.ts` - JSON Schema для диалога подтверждения удаления отчёта. Используется в confirmation dialog для отображения информации об удаляемом отчёте и подтверждения действия.

## Размер и структура

- **Размер:** 22 строки
- **Тип:** TypeScript модуль с экспортируемым объектом JSON Schema
- **Использование:** Confirmation dialog, информационное отображение
- **Связь:** ListComponent, DetailComponent, report-schema.json

## Назначение схемы удаления

### Особенности delete-schema:

1. **Не для ввода данных** - для отображения информации
2. **Подтверждение действия** - показать что именно удаляется
3. **Read-only** - все поля только для чтения
4. **Безопасность** - предотвращение случайного удаления

## Полный код с объяснениями

### Импорты

```typescript
import reportSchemaJson from '../../../schemas/report-schema.json';
import { resolveRef } from '../../../services/schema-resolver';
```

**Объяснение:**
- Те же импорты для доступа к базовым определениям
- Переиспользуем только базовые свойства Item

### Извлечение определений

```typescript
const ref = reportSchemaJson.definitions.Report.allOf[0]!.$ref!;
const baseProps = resolveRef(ref + '/properties')!;
```

**Логика:**
- Берём только `baseProps` (из Item)
- НЕ берём `reportDef` (специфичные свойства Report)
- Нужны только `name` и `id` для идентификации

**Почему только базовые свойства?**
- Для подтверждения удаления достаточно name и id
- Не нужны status, subtype, enabled и др.

### Схема подтверждения удаления

```typescript
export const deleteReportSchema = {
  title: "Delete Report",
  type: "object",
  properties: {
    name: {
      ...baseProps['name'],
      title: "Report Name"
    },
    id: {
      ...baseProps['id'],
      title: "Report ID"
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
  title: "Report Name"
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
  "title": "Report Name"
}
```

**Объяснение:**
- Показывает название удаляемого отчёта
- Обязательное поле (в `required`)
- Помогает пользователю убедиться что удаляет правильный отчёт

**Использование в диалоге:**
```typescript
// Передаём данные в диалог:
const dialogData = {
  name: report.name,
  id: report.id
};
```

### Поле: id

```typescript
id: {
  ...baseProps['id'],
  title: "Report ID"
}
```

**Базовое определение (из Item):**
```json
{
  "type": "string",
  "description": "Internal identifier"
}
```

**После переопределения:**
```json
{
  "type": "string",
  "description": "Internal identifier",
  "title": "Report ID"
}
```

**Объяснение:**
- Показывает внутренний ID (например, "RPT-123")
- Дополнительная идентификация для пользователя
- Опциональное (не в `required`)

**Зачем показывать ID?**
- Если есть несколько отчётов с похожими названиями
- Для администраторов, работающих с ID напрямую
- Дополнительная защита от ошибок

### Required fields

```typescript
required: ["name"]
```

**Объяснение:**
- Только `name` обязательно
- `id` опционально (может не отображаться в диалоге)

## Отсутствующие поля

### Не включены в delete-report.schema:

**uuid** - не показывается пользователю:
```typescript
// Не в схеме, но используется для удаления
dataService.delete(report.uuid);
```

**description** - не нужно для подтверждения:
```typescript
// Слишком длинное, не помогает идентифицировать
```

**status, type, subtype, enabled** - не релевантны:
```typescript
// Не помогают подтвердить удаление
```

**items** - данные отчёта:
```typescript
// Слишком объёмные для диалога
```

**meta** - метаданные:
```typescript
// Не нужны для подтверждения
```

## Использование в компоненте

### Сценарий 1: Удаление из списка (ListComponent)

```typescript
import { deleteReportSchema } from '../json-schemas/delete-report.schema';

export class ListComponent {
  onDelete(report: Report) {
    // Открываем confirmation dialog
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '400px',
      data: {
        title: deleteReportSchema.title,
        message: 'Are you sure you want to delete this report? This action cannot be undone.',
        fields: {
          name: report.name,
          id: report.id
        },
        confirmText: 'Delete',
        confirmColor: 'warn'
      }
    });

    dialogRef.afterClosed().subscribe(confirmed => {
      if (confirmed) {
        this.dataService.delete(report.uuid).subscribe({
          next: () => {
            this.snackBar.open('Report deleted successfully', 'Close', {
              duration: 3000
            });
            this.loadReports(); // Обновляем список
          },
          error: (err) => {
            this.snackBar.open('Failed to delete report', 'Close', {
              duration: 5000
            });
            console.error('Delete failed:', err);
          }
        });
      }
    });
  }
}
```

### Сценарий 2: Удаление из детального просмотра (DetailComponent)

```typescript
export class DetailComponent {
  currentReport: Report;

  onDelete() {
    const dialogRef = this.dialog.open(ConfirmDialogComponent, {
      width: '400px',
      data: {
        title: 'Delete Report',
        message: `You are about to delete "${this.currentReport.name}". This action cannot be undone.`,
        fields: {
          name: this.currentReport.name,
          id: this.currentReport.id
        },
        confirmText: 'Delete Permanently',
        confirmColor: 'warn'
      }
    });

    dialogRef.afterClosed().subscribe(confirmed => {
      if (confirmed) {
        this.dataService.delete(this.currentReport.uuid).subscribe(() => {
          this.router.navigate(['/report']);
        });
      }
    });
  }
}
```

### Компонент ConfirmDialogComponent:

```typescript
@Component({
  selector: 'app-confirm-dialog',
  template: `
    <h2 mat-dialog-title>{{ data.title }}</h2>

    <mat-dialog-content>
      <p class="warning-text">{{ data.message }}</p>

      <div class="report-info">
        <div class="field">
          <strong>Report Name:</strong>
          <span>{{ data.fields.name }}</span>
        </div>
        <div class="field" *ngIf="data.fields.id">
          <strong>Report ID:</strong>
          <span>{{ data.fields.id }}</span>
        </div>
      </div>
    </mat-dialog-content>

    <mat-dialog-actions align="end">
      <button mat-button (click)="onCancel()">Cancel</button>
      <button
        mat-raised-button
        [color]="data.confirmColor"
        (click)="onConfirm()">
        {{ data.confirmText }}
      </button>
    </mat-dialog-actions>
  `,
  styles: [`
    .warning-text {
      color: #f44336;
      font-weight: 500;
      margin-bottom: 16px;
    }

    .report-info {
      background: #f5f5f5;
      padding: 12px;
      border-radius: 4px;
    }

    .field {
      display: flex;
      margin-bottom: 8px;
    }

    .field strong {
      min-width: 120px;
    }
  `]
})
export class ConfirmDialogComponent {
  constructor(
    public dialogRef: MatDialogRef<ConfirmDialogComponent>,
    @Inject(MAT_DIALOG_DATA) public data: any
  ) {}

  onCancel(): void {
    this.dialogRef.close(false);
  }

  onConfirm(): void {
    this.dialogRef.close(true);
  }
}
```

## Визуализация диалога

```
┌────────────────────────────────────────┐
│ Delete Report                       ✕  │
├────────────────────────────────────────┤
│                                        │
│ ⚠ Are you sure you want to delete     │
│   this report? This action cannot be   │
│   undone.                              │
│                                        │
│ ┌────────────────────────────────────┐ │
│ │ Report Name:  Q4 Behavior Analysis │ │
│ │ Report ID:    RPT-1730284800000    │ │
│ └────────────────────────────────────┘ │
│                                        │
│                    [Cancel] [Delete]   │
└────────────────────────────────────────┘
```

## Паттерн подтверждения удаления

### 1. Два шага для безопасности:

```typescript
// Шаг 1: Показать диалог с информацией
const dialogRef = this.dialog.open(ConfirmDialogComponent, { data });

// Шаг 2: Выполнить удаление только после подтверждения
dialogRef.afterClosed().subscribe(confirmed => {
  if (confirmed) {
    this.dataService.delete(uuid).subscribe(...);
  }
});
```

### 2. Явное подтверждение:

```typescript
// GOOD: Пользователь явно подтверждает
<button mat-raised-button color="warn" (click)="onConfirm()">
  Delete Permanently
</button>

// BAD: Удаление без подтверждения
<button (click)="deleteReport()">Delete</button> // ❌
```

### 3. Предупреждение о необратимости:

```typescript
message: 'This action cannot be undone.'
```

### 4. Визуальное выделение опасного действия:

```typescript
confirmColor: 'warn'  // Красная кнопка
```

## Best Practices для удаления

### 1. Всегда показывайте confirmation dialog:

```typescript
// GOOD:
onDelete(report: Report) {
  this.dialog.open(ConfirmDialogComponent, {
    data: { report }
  }).afterClosed().subscribe(confirmed => {
    if (confirmed) {
      this.performDelete(report.uuid);
    }
  });
}

// BAD:
onDelete(report: Report) {
  this.dataService.delete(report.uuid).subscribe(); // ❌ Без подтверждения
}
```

### 2. Показывайте feedback после удаления:

```typescript
this.dataService.delete(uuid).subscribe({
  next: () => {
    this.snackBar.open('Report deleted', 'Close', { duration: 3000 });
  },
  error: (err) => {
    this.snackBar.open('Failed to delete', 'Close', { duration: 5000 });
  }
});
```

### 3. Обновляйте UI после удаления:

```typescript
// В ListComponent:
this.dataService.delete(uuid).subscribe(() => {
  this.loadReports(); // Перезагрузить список
});

// В DetailComponent:
this.dataService.delete(uuid).subscribe(() => {
  this.router.navigate(['/report']); // Вернуться к списку
});
```

### 4. Обрабатывайте ошибки:

```typescript
this.dataService.delete(uuid).subscribe({
  next: () => { /* Success */ },
  error: (err) => {
    if (err.status === 404) {
      this.snackBar.open('Report not found', 'Close');
    } else if (err.status === 403) {
      this.snackBar.open('Permission denied', 'Close');
    } else {
      this.snackBar.open('Delete failed', 'Close');
    }
  }
});
```

## Продвинутые сценарии

### Soft Delete (мягкое удаление):

```typescript
// Вместо полного удаления:
softDelete(report: Report) {
  const updated: Report = {
    ...report,
    enabled: false,
    meta: {
      ...report.meta,
      deletedAt: new Date().toISOString(),
      deletedBy: this.authService.getCurrentUserId()
    }
  };

  this.dataService.update(updated).subscribe(() => {
    this.snackBar.open('Report archived', 'Undo', {
      duration: 5000
    }).onAction().subscribe(() => {
      this.undoDelete(report);
    });
  });
}
```

### Undo функциональность:

```typescript
undoDelete(report: Report) {
  const restored: Report = {
    ...report,
    enabled: true,
    meta: {
      ...report.meta,
      deletedAt: undefined,
      deletedBy: undefined
    }
  };

  this.dataService.update(restored).subscribe(() => {
    this.snackBar.open('Report restored', 'Close');
  });
}
```

### Batch Delete (множественное удаление):

```typescript
onDeleteSelected() {
  const selectedReports = this.selection.selected;

  const dialogRef = this.dialog.open(ConfirmDialogComponent, {
    data: {
      title: 'Delete Multiple Reports',
      message: `You are about to delete ${selectedReports.length} reports. This action cannot be undone.`,
      confirmText: 'Delete All',
      confirmColor: 'warn'
    }
  });

  dialogRef.afterClosed().subscribe(confirmed => {
    if (confirmed) {
      const deleteRequests = selectedReports.map(r =>
        this.dataService.delete(r.uuid)
      );

      forkJoin(deleteRequests).subscribe(() => {
        this.snackBar.open(`${selectedReports.length} reports deleted`, 'Close');
        this.selection.clear();
        this.loadReports();
      });
    }
  });
}
```

## Связь с другими схемами

```
┌────────────────────────┐
│  report-schema.json    │
│  (базовая схема)       │
└───────────┬────────────┘
            │
            ├─────────────────────────┐
            │                         │
            ▼                         ▼
┌───────────────────┐      ┌──────────────────┐
│ add-report.schema │      │ update-report    │
│ - Создание        │      │ - Редактирование │
│ - Input data      │      │ - Edit fields    │
└───────────────────┘      └──────────────────┘
            │
            ▼
┌───────────────────┐
│ delete-report     │
│ - Подтверждение   │
│ - Display only    │
└───────────────────┘
```

## Сравнение схем

| Схема           | Цель           | Поля           | Редактирование | Валидация |
|-----------------|----------------|----------------|----------------|-----------|
| add-report      | Создание       | Все основные   | Да             | Строгая   |
| update-report   | Редактирование | Редактируемые  | Да             | Строгая   |
| delete-report   | Подтверждение  | name, id       | Нет            | Нет       |

## Безопасность удаления

### 1. Подтверждение пользователя:
```typescript
dialogRef.afterClosed().subscribe(confirmed => {
  if (confirmed) { /* delete */ }
});
```

### 2. Проверка прав доступа:
```typescript
if (!this.authService.canDelete(report)) {
  this.snackBar.open('Permission denied', 'Close');
  return;
}
```

### 3. Cascade delete предупреждение:
```typescript
const relatedItems = this.getRelatedItems(report);
if (relatedItems.length > 0) {
  message = `This will also delete ${relatedItems.length} related items.`;
}
```

### 4. Audit log:
```typescript
this.auditService.log({
  action: 'DELETE',
  entity: 'Report',
  entityId: report.uuid,
  userId: this.authService.getCurrentUserId(),
  timestamp: new Date().toISOString(),
  data: { name: report.name, id: report.id }
});
```

## Заключение

`delete-report.schema.ts` - это специализированная схема для подтверждения удаления, которая:

- Показывает минимальную необходимую информацию
- Помогает пользователю убедиться в правильности действия
- Предотвращает случайное удаление
- Является частью безопасного UX паттерна удаления

Правильное использование этой схемы обеспечивает:
- Защиту от случайных ошибок
- Прозрачность действий
- Хороший пользовательский опыт
- Соответствие best practices

Это важная часть CRUD функциональности, обеспечивающая безопасное и контролируемое удаление данных.
