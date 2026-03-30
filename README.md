# HW36 — Clean Architecture + MVVM

> **День 37** — Переход от простых паттернов к production-ready архитектуре

Flutter-приложение **"Список задач"**, реализованное по принципам **Clean Architecture** с паттерном **MVVM** и **Dependency Injection** через `get_it`.

---

## Скриншоты

### Главный экран — список задач
<img src="images/main.png" width="300" alt="Главный экран">

*Статистика задач (Всего / Готово / Осталось), список с датами, свайп для удаления*

### Добавление новой задачи
<img src="images/add_task.png" width="300" alt="Добавление задачи">

*Диалог добавления задачи с валидацией пустого поля*

---

## Архитектура

Зависимости направлены **строго внутрь**: Presentation → Domain ← Data

```
lib/
├── main.dart                                # Точка входа
├── injection.dart                           # Composition Root (DI)
│
├── presentation/                            # Слой UI
│   ├── screens/
│   │   └── tasks_screen.dart               # View — только отображение
│   └── viewmodels/
│       └── tasks_viewmodel.dart            # ViewModel — управление состоянием
│
├── domain/                                  # Ядро (чистая бизнес-логика)
│   ├── entities/
│   │   └── task.dart                        # Entity — бизнес-объект
│   ├── repositories/
│   │   └── tasks_repository.dart           # Repository Interface — контракт
│   └── usecases/
│       ├── get_tasks_usecase.dart           # Получить задачи
│       ├── add_task_usecase.dart            # Добавить задачу
│       ├── toggle_task_usecase.dart         # Переключить статус
│       └── delete_task_usecase.dart        # Удалить задачу
│
└── data/                                    # Слой данных
    ├── models/
    │   └── task_model.dart                  # Model (JSON-сериализация)
    ├── datasources/
    │   └── local_tasks_datasource.dart     # DataSource — источник данных
    └── repositories/
        └── tasks_repository_impl.dart      # Реализация Repository
```

---

## Описание слоёв

### Presentation
- **View** (`TasksScreen`) — подписывается на ViewModel, только рендерит UI
- **ViewModel** (`TasksViewModel extends ChangeNotifier`) — хранит состояние (`isLoading`, `tasks`, `errorMessage`), вызывает UseCases

### Domain (независим от фреймворков)
- **Entity** (`Task`) — иммутабельный бизнес-объект без зависимостей
- **Repository Interface** — абстракция, Domain не знает об источнике данных
- **UseCases** — один сценарий = один класс, вызываются как функции через `call()`

### Data
- **TaskModel** — модель с JSON-сериализацией, конвертируется в Entity
- **LocalTasksDataSource** — in-memory хранилище (легко заменить на Firestore/API)
- **TasksRepositoryImpl** — реализует интерфейс Domain, конвертирует Model → Entity

---

## Dependency Injection (get_it)

```dart
void setupDependencies() {
  // Singleton — один объект на всё приложение
  getIt.registerLazySingleton<TasksDataSource>(() => LocalTasksDataSource());
  getIt.registerLazySingleton<TasksRepository>(() => TasksRepositoryImpl(getIt()));

  // Factory — новый объект при каждом запросе
  getIt.registerFactory(() => GetTasksUseCase(getIt()));
  getIt.registerFactory(() => AddTaskUseCase(getIt()));
  getIt.registerFactory(() => ToggleTaskUseCase(getIt()));
  getIt.registerFactory(() => DeleteTaskUseCase(getIt()));

  // ViewModel
  getIt.registerFactory(() => TasksViewModel(getIt(), getIt(), getIt(), getIt()));
}
```

---

## Поток данных

```
View → ViewModel → UseCase → Repository (interface) → RepositoryImpl → DataSource
```

**Ключевое правило:** Presentation не знает об источнике данных. Можно заменить `LocalTasksDataSource` на `FirestoreDataSource` без изменения Domain и Presentation.

---

## Функциональность

- Загрузка списка задач при старте
- Добавление задачи через диалог с валидацией
- Отметить задачу выполненной (чекбокс)
- Удаление задачи свайпом влево
- Статистика: Всего / Готово / Осталось
- Обработка ошибок через SnackBar

---

## Запуск

```bash
flutter pub get
flutter run
```

## Зависимости

| Пакет | Назначение |
|-------|-----------|
| `get_it` | Dependency Injection |
