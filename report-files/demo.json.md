# Документация: demo.json

## Расположение

```
src/app/pages/report/json-datas/demo.json
```

## Назначение

Демонстрационные данные отчётов для работы приложения без backend. Содержит предзагруженные отчёты с полной структурой данных включая настройки паттернов поведения и результаты анализа.

## Структура

```json
{
  "units": [
    {
      "uuid": "rpt-550e8400-e29b-41d4-a716-446655440001",
      "id": "RPT-001",
      "name": "Отчёт по интервью Иванова И.И.",
      "description": "Детальный анализ поведенческих реакций",
      "type": "report",
      "subtype": "single",
      "status": "ready",
      "enabled": true,
      "items": {
        "reportType": "single",
        "interviewUuids": ["e90dfff4-cd6c-467b-8ead-3d443661ddde"],
        "stage": "ready",
        "generationDuration": 3245,
        "behaviorPatterns": { ... },
        "createdAt": "2025-10-15T10:30:00Z",
        "completedAt": "2025-10-15T11:24:05Z"
      },
      "meta": {
        "createdBy": "demo-user",
        "createdAt": "2025-10-15T10:30:00Z"
      }
    },
    ...
  ]
}
```

## Ключевые поля

**Верхний уровень (Report):**
- `uuid` - глобальный идентификатор
- `id` - человекочитаемый ID (RPT-001)
- `name` - название отчёта
- `type` - всегда "report"
- `subtype` - "single" или "dataset"
- `status` - "pending" | "processing" | "ready" | "failed"

**items (ReportData):**
- `reportType` - тип отчёта
- `interviewUuids` - массив UUID интервью для анализа
- `stage` - стадия обработки
- `generationDuration` - длительность генерации (секунды)
- `behaviorPatterns` - настройки детекции поведения
- `analysis` - результаты анализа (aiResults, humanResults, comparison)

**behaviorPatterns:**

Структура паттернов для детекции аффилиативного и агонистического поведения:

```json
{
  "affiliative": {
    "mimicFeatures": {
      "motorUnits": [
        {"name": "browRaiser", "displayName": "Поднятие брови", "enabled": true},
        {"name": "mouthSmile", "displayName": "Улыбка", "enabled": true}
      ],
      "emotions": [
        {"name": "joy", "displayName": "Радость", "enabled": true},
        {"name": "surprise", "displayName": "Удивление", "enabled": true}
      ]
    },
    "poseFeatures": {
      "skeleton": false,
      "head": {"bbox": true, "angles": true}
    },
    "gestureFeatures": {
      "categories": [
        {"name": "handOpen", "displayName": "Открытая ладонь", "enabled": true}
      ]
    },
    "speechFeatures": {"enabled": false},
    "lexicalFeatures": {"enabled": false}
  },
  "agonistic": { ... }
}
```

**Категории признаков:**
1. **mimicFeatures** - мимические признаки (моторные единицы, эмоции)
2. **poseFeatures** - позные признаки (скелет, голова)
3. **gestureFeatures** - жесты
4. **speechFeatures** - речевые признаки (просодия, темп)
5. **lexicalFeatures** - лексические признаки (тональность)

## Использование

```typescript
import demo from './json-datas/demo.json';

@Injectable()
export class ReportDemoService {
  private readonly base: Report[] = (demo as ReportList).units ?? [];

  constructor() {
    // base содержит предзагруженные отчёты
  }
}
```

**Роль в приложении:**
1. **Базовые данные** - неизменяемый источник отчётов
2. **Merge с overrides** - комбинируется с изменениями из localStorage
3. **Fallback** - используется если API недоступен
4. **Demo режим** - полнофункциональная работа без backend

## Преимущества

- **Полнофункциональность** - все features доступны без backend
- **Быстрый старт** - данные загружаются мгновенно
- **Offline работа** - не требует сетевого подключения
- **Предсказуемость** - фиксированные тестовые данные
- **Разработка** - удобно для фронтенд разработки

## Связь с другими файлами

```
demo.json
   ↓
ReportDemoService loads
   ↓
Merges with localStorage overrides
   ↓
BehaviorSubject emits
   ↓
Components receive data
```

## Заключение

`demo.json` - критически важный файл для demo режима, обеспечивающий:
- Предзагруженные отчёты для демонстрации
- Полную структуру данных с behaviorPatterns
- Базу для merge с пользовательскими изменениями
- Fallback при недоступности API

Позволяет приложению работать полностью автономно без backend сервера.
