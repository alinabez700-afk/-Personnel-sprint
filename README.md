# Персонал+ — автотести продукту «Персонал+» (Команда E, ФБ-45, спринти 4–5)
Дисципліна «Технології забезпечення якості програмних засобів», командний формат, спринти 4–5.
Продукт: П3 «Персонал+» (slug `personal`). Demo: https://opensource-demo.orangehrmlive.com. Досьє якості: https://github.com/alinabez700-afk/-Personnel-sprint/tree/main/docs (спринт 1 — `docs/sprint1/`).

## Склад команди і ролі
| ПІБ | GitHub | Роль С4 | Роль С5 |
|-----|--------|---------|---------|
| Безугла Аліна | @alinabez700-afk | Керівник тестування + Скрам-майстер/рецензент | Тест-аналітик |
| Вилінська Злата | @zlatavylinska-cmd | Інженер з тестування (SDET) | Керівник тестування + Скрам-майстер/рецензент |
| Морквич Юлія | @Yuliamorkvych | Тест-аналітик | Інженер з тестування |

## Вимоги до середовища
JDK 17 (Temurin), Maven 3.9, Chrome або Firefox (драйвер ставить Selenium Manager; потрібен інтернет під час першого запуску), JUnit 5.10.2, selenium-java 4.21.0.

## Як зібрати і запустити
```
git clone <URL репозиторію>
cd <папка>
mvn clean test                          # лише швидкі юніт-тести (UI з тегом ui вимкнено)
mvn test -DexcludedGroups=none          # юніт + UI-сценарії WebDriver
mvn test -Dtest=PayrollCalculatorTest   # один клас
```
Звіти Surefire: `target/surefire-reports/`. Підсумок запуску: `docs/sprint4/surefire-summary.md`.
Модуль бізнес-логіки v1 (3 класи, без змін) лежить у `src/main/java/ua/kpi/tzyapz/personal/`; виправлення прийдуть у v2.
Очікувано: на v1 частина юніт-тестів червона — це знайдені дефекти модуля (кожен має звіт BUG-007… у docs/sprint4/bug-reports.md).

## Структура
```
src/main/java/ua/kpi/tzyapz/personal/      модуль v1 (LeaveCalculator, PayrollCalculator, EmployeeValidator)
src/test/java/ua/kpi/tzyapz/personal/      юніт-тести JUnit 5: <Клас>Test.java
src/test/java/ua/kpi/tzyapz/personal/ui/   WebDriver-сценарії (@Tag("ui")): LoginUiTest, NavigationUiTest
selenium-ide/personal.side                 проєкт Selenium IDE (2 сценарії); export/ — Java-чернетка
docs/sprint4/                                    automation, coverage-matrix, ui-scenarios, bug-reports, surefire-summary, tasks, retro, review-checklist
```

## Що покрито
| Тест-клас | Вимоги | Методів | Автор |
|-----------|--------|---------|-------|
| LeaveCalculatorTest | BL-10, BL-20, BL-30, BL-40 | 9 | Морквич Юлія |
| PayrollCalculatorTest | BL-50, BL-60, BL-70 | 8 | Вилінська Злата |
| EmployeeValidatorTest | BL-80 | 10 | Безугла Аліна |
| ui/LoginUiTest, ui/NavigationUiTest | TC-001, TC-002, TC-003, TC-006, TC-014, TC-020 (F-10, F-20, F-40, F-90, GUI-10, GUI-30, GUI-40) | 8 | Вилінська Злата |
Повна матриця з межами та рецензентами — `docs/sprint4/coverage-matrix.md`; UI — `docs/sprint4/ui-scenarios.md`.

## Дефекти
Реєстр дефектів ведеться таблицею, як у спринті 3 (GitHub Issues команда не використовує): `docs/sprint4/bug-reports.md`, нумерація продовжує BUG-001…006 → BUG-007… (мітка module). Шаблон і зведення — в тому самому файлі.

## Версії
- v1 — спринт 4: тег `v1-sprint4`, результат `mvn test`: `mvn clean test`: Tests run: 72, Failures: 13 (6 дефектів) (з UI: 80 / 13, 19.11.2026); повний протокол — docs/sprint4/surefire-summary.md
- v2 — спринт 5: модуль `code/modules/personal/v2` (2.0.0), ті самі тести без змін: `cd code/modules/personal/v2 && mvn test -DexcludedGroups=none` → Tests run: 80, Failures: 4 (13.12.2026). Звіти — `docs/sprint5/surefire-v2/`.

## Спринт 5 — регресія і звіт про якість
Досьє: [`docs/sprint5/`](docs/sprint5/README.md). **Рішення: NO-GO** — регресійний дефект BUG-013 (BL-40) відкритий; покриття вимог High 95,5 % < 100 % (S-20 без кейсу); pass rate 89,9 % < 90 %.
| Артефакт | Файл |
|---|---|
| План регресії, критерії go/no-go | `docs/sprint5/regression-plan.md` |
| Журнал регресії (100 кейсів) | `docs/sprint5/regression-log.xlsx` |
| Матриця простежуваності (39 вимог) | `docs/sprint5/traceability-matrix.xlsx` |
| Трекер після регресії + BUG-013 | `docs/sprint5/defects-regression.md` |
| Звіти Surefire v1 / v2 | `docs/sprint5/surefire-v1/`, `docs/sprint5/surefire-v2/` |
| Звіт про якість продукту | `docs/sprint5/quality-report.pdf` (`.docx`) |
| Презентація захисту | `docs/sprint5/presentation.pdf` (`.pptx`) |
| Рецензія, задачі, ретро семестру | `docs/sprint5/review-checklist.md`, `tasks.md`, `retro-semester.md` |

