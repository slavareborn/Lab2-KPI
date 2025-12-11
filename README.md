# Library Management System – Lab 2

Артефакти лабораторної роботи за темою моделювання вимог.

## Use Case Diagram
- Графіка: `images/Untitled Diagram.drawio.png`
- Декларативний опис (PlantUML) – файл `library.puml` або фрагмент нижче:
```
@startuml
actor "User" as U
actor "Librarian" as L extends U
actor "Payment System" as PS

usecase "Register" as UC1
usecase "Login" as UC2
usecase "Search Book" as UC3
usecase "View Book Details" as UC4
usecase "Reserve Book" as UC5
usecase "Borrow Book" as UC6
usecase "Return Book" as UC7
usecase "Pay Fine" as UC8
usecase "Calculate Fine" as UC9
usecase "Manage Books" as UC10

U --> UC1
U --> UC2
U --> UC3
U --> UC4
U --> UC5
U --> UC6
U --> UC7
U --> UC8
UC8 .> UC9 : <<include>>
UC8 --> PS : <<extend>>

L --> UC10
@enduml
```

## Список вимог
### Functional Requirements (FR)
- FR1: Користувач може зареєструвати обліковий запис (UC1).
- FR2: Користувач може увійти до системи (UC2).
- FR3: Користувач може шукати книги за критеріями (UC3).
- FR4: Користувач може переглядати деталі книги (UC4).
- FR5: Користувач може зарезервувати книгу (UC5).
- FR6: Користувач може оформити позичання книги (UC6).
- FR7: Користувач може повернути книгу (UC7).
- FR8: Користувач може сплатити штраф, якщо є заборгованість (UC8, UC9).
- FR9: Бібліотекар може керувати каталогом книг (створення/оновлення/видалення записів) (UC10).

### Non-Functional Requirements (NFR)
- NFR1 (Security): Аутентифікація користувачів та рольова авторизація.
- NFR2 (Availability): Система доступна 24/7 з мінімальним простоєм.
- NFR3 (Performance): Пошук та перегляд деталей книги виконуються ≤2 cек.
- NFR4 (Usability): Інтерфейс підтримує українську та англійську мови.
- NFR5 (Reliability): Журналюються всі операції позичання/повернення/оплат для аудиту.

## Матриця трасування (FR ↔ Use Cases)
| FR | Опис | Use Cases |
| --- | --- | --- |
| FR1 | Реєстрація облікового запису | UC1 |
| FR2 | Вхід до системи | UC2 |
| FR3 | Пошук книги | UC3 |
| FR4 | Перегляд деталей книги | UC4 |
| FR5 | Резервування книги | UC5 |
| FR6 | Позичання книги | UC6 |
| FR7 | Повернення книги | UC7 |
| FR8 | Оплата та розрахунок штрафу | UC8, UC9 |
| FR9 | Керування каталогом (бібліотекар) | UC10 |
