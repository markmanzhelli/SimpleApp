# Простое iOS приложение с UI автотестами

Элементарное iOS приложение на Swift с UI автотестами для запуска в Xcode.

## Структура проекта

```
SimpleApp/
├── SimpleAppApp.swift      # Точка входа приложения
└── ContentView.swift       # Основной UI

SimpleAppUITests/
└── SimpleAppUITests.swift  # UI автотесты
```

## Функциональность приложения

Приложение содержит:
- **Счетчик** с кнопками увеличения/уменьшения
- **Текстовое поле** для ввода
- **Кнопку показа алерта** с введенным текстом

## Как запустить в Xcode

### Вариант 1: Создать новый проект и добавить файлы

1. Откройте Xcode
2. Создайте новый проект:
   - File → New → Project
   - Выберите "iOS" → "App"
   - Назовите проект `SimpleApp`
   - Выберите SwiftUI для Interface
   - Сохраните проект

3. Добавьте файлы:
   - Скопируйте `SimpleApp/SimpleAppApp.swift` в основную папку проекта
   - Скопируйте `SimpleApp/ContentView.swift` в основную папку проекта
   - Скопируйте `SimpleAppUITests/SimpleAppUITests.swift` в папку UI тестов

4. Замените автоматически созданные файлы содержимым из этого проекта

### Вариант 2: Использовать существующие файлы напрямую

1. Откройте Xcode
2. File → New → Project
3. Создайте iOS App проект с SwiftUI
4. Удалите автоматически созданные файлы
5. Добавьте файлы из папки `SimpleApp/` в основной target
6. Добавьте файлы из папки `SimpleAppUITests/` в UI Test target

## Запуск тестов

1. Выберите схему `SimpleAppUITests` в Xcode
2. Нажмите `Cmd + U` или Product → Test
3. Все тесты должны пройти успешно

## Тесты

Проект содержит следующие UI тесты:

- `testMainTitleExists` - проверка наличия главного заголовка
- `testCounterIncrement` - тест увеличения счетчика
- `testCounterDecrement` - тест уменьшения счетчика
- `testTextFieldInput` - тест ввода текста
- `testAlertButton` - тест показа алерта
- `testFullUserFlow` - комплексный тест пользовательского сценария

## Требования

- Xcode 14.0 или новее
- iOS 16.0+ (для SwiftUI)
- Swift 5.7+

## Примечания

- Все UI элементы имеют `accessibilityIdentifier` для удобного тестирования
- Тесты используют XCTest framework
- Приложение использует SwiftUI для интерфейса

