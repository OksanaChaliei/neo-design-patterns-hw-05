# neo-design-patterns-hw-05

## Домашнє завдання з Design Patterns

Цей проєкт демонструє реалізацію двох структурних патернів проєктування у TypeScript:

- Adapter
- Facade

Застосунок є CLI-утилітою для аналізу файлової системи та генерації звітів у різних форматах.


## Можливості застосунку

- Рекурсивний аналіз директорії
- Підрахунок кількості файлів і директорій
- Обчислення загального розміру файлів
- Статистика розширень файлів
- Генерація звітів у форматах JSON, CSV та XML
- Автоматичне створення папки reports/
- Генерація файлів звітів із часовою міткою


## Використані патерни

### Adapter

Патерн Adapter використовується для перетворення об’єкта `DirectoryReport` у різні формати:

- JsonReportAdapter
- CsvReportAdapter
- XmlReportAdapter

Усі адаптери реалізують спільний інтерфейс `ReportAdapter`.

### Facade

У проєкті реалізована дворівнева архітектура фасадів:

- `AnalyzerFacade` — низькорівневий фасад для аналізу та форматування
- `ReportManager` — високорівневий фасад для керування повним життєвим циклом звіту


## Структура проєкту

```txt
src/
├── AnalyzerFacade.ts
├── CsvReportAdapter.ts
├── DirectoryAnalyzer.ts
├── DirectoryReport.ts
├── JsonReportAdapter.ts
├── main.ts
├── ReportAdapter.ts
├── ReportManager.ts
└── XmlReportAdapter.ts
```


## Встановлення

```bash
npm install
```


## Запуск застосунку

### JSON звіт

```bash
npx ts-node src/main.ts . json
```

### CSV звіт

```bash
npx ts-node src/main.ts . csv
```

### XML звіт

```bash
npx ts-node src/main.ts . xml
```


## Результат

Згенеровані звіти автоматично зберігаються у директорію `reports/`.

Приклад:

```txt
reports/report-2026-05-27T14-33-30-803Z.xml
```


## Технології

- TypeScript
- Node.js
- fs
- path