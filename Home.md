# DashBridge: руководство пользователя

Настройки расширения и работа с Grafana: подключение, инструменты панелей, расчёты CPU/RAM, профили, снимки, сообщения и массовый сбор.

Начните с [первого запуска](https://github.com/Phuoctonge/DashBridge/wiki/Quick-start). Для конкретного поля или переключателя используйте справочники ниже.

Установка и обновление: [официальные выпуски](https://github.com/Phuoctonge/DashBridge/releases) и [инструкция в репозитории](https://github.com/Phuoctonge/DashBridge).

## Полный справочник

| Раздел | Что объясняет |
|---|---|
| [Каждое поле общих настроек](https://github.com/Phuoctonge/DashBridge/wiki/Settings-reference) | Действие при включении/выключении, defaults, сохранение и ошибки |
| [Вкладка Grafana в popup](https://github.com/Phuoctonge/DashBridge/wiki/Popup-Grafana) | Ссылки, сбор, отладка и очистка; отдельно — отключённая необязательная функция времени |
| [Почему нет CPU/RAM и как они считаются](https://github.com/Phuoctonge/DashBridge/wiki/Metric-recognition) | Подключения, названия, полный набор, ключевые слова, формулы и анализ |
| [Каждый переключатель графика](https://github.com/Phuoctonge/DashBridge/wiki/Panel-reference) | Внешний вид, столбцы, фильтры, порог, уведомления и серии |
| [Все действия единого дашборда](https://github.com/Phuoctonge/DashBridge/wiki/Dashboard-reference) | Профили, добавление, карточки, время, refresh, переменные и курсор |
| [Все настройки сообщения](https://github.com/Phuoctonge/DashBridge/wiki/Report-reference) | Источники SLA, warning, условия, расчёты, подстановки и коллаж |
| [Все параметры Batch / Series](https://github.com/Phuoctonge/DashBridge/wiki/Batch-reference) | Выбор панелей, интервалы, правила, режимы и обработка ошибок |
| [Диагностика Grafana](https://github.com/Phuoctonge/DashBridge/wiki/Diagnostic-tools) | Test Runner, выбор сценариев, статусы и экспорт результатов |

## Начните здесь

1. [Подключите Grafana и проверьте кнопки](https://github.com/Phuoctonge/DashBridge/wiki/Quick-start).
2. [Разберитесь в общих настройках](https://github.com/Phuoctonge/DashBridge/wiki/Settings).
3. [Настройте одну панель в обычной Grafana](https://github.com/Phuoctonge/DashBridge/wiki/Grafana-panels).
4. [Соберите свой единый дашборд](https://github.com/Phuoctonge/DashBridge/wiki/DashBridge-dashboard).
5. [Сохраните изображение или подготовьте сообщение](https://github.com/Phuoctonge/DashBridge/wiki/Screenshots-and-reports).
6. [Соберите много изображений в ZIP](https://github.com/Phuoctonge/DashBridge/wiki/Batch).

Если результат отличается от ожидаемого, откройте [«Если не работает»](https://github.com/Phuoctonge/DashBridge/wiki/Troubleshooting).

## Где искать функцию

| Задача | Где работать |
|---|---|
| Открыть сохранённую ссылку на Grafana | Значок DashBridge → Grafana → Дашборды |
| Добавить кнопки на графики Grafana | Настройки → Grafana → Подключение |
| Изменить вид одной панели | Меню DashBridge у панели → Настройки графика |
| Собрать панели нескольких дашбордов вместе | Единый дашборд Grafana |
| Получить список самых загруженных серверов | Анализ CPU/RAM у панели |
| Сохранить одну панель | Кнопки PNG/копирования у панели или карточки |
| Подготовить текст и коллаж | Единый дашборд → Сообщение |
| Собрать панели за несколько периодов | Массовый сбор / Batch |
| Сохранить настройки для переноса | Настройки → Управление данными → Экспорт (JSON) |
