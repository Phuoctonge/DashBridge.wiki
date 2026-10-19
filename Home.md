# DashBridge: руководство пользователя

Настройки расширения и работа с Grafana: подключение, инструменты панелей, расчёты CPU/RAM, профили, снимки, сообщения и массовый сбор.

Начните с [первого запуска](https://github.com/Phuoctonge/DashBridge/wiki/Quick-start). Для конкретного поля или переключателя используйте справочники ниже.

Установка и обновление: [официальные выпуски](https://github.com/Phuoctonge/DashBridge/releases) и [инструкция в репозитории](https://github.com/Phuoctonge/DashBridge).

## Начало работы

1. [Подключите Grafana и проверьте кнопки](https://github.com/Phuoctonge/DashBridge/wiki/Quick-start).
2. [Разберитесь в общих настройках](https://github.com/Phuoctonge/DashBridge/wiki/Settings).
3. [Настройте одну панель в обычной Grafana](https://github.com/Phuoctonge/DashBridge/wiki/Grafana-panels).
4. [Соберите свой единый дашборд](https://github.com/Phuoctonge/DashBridge/wiki/DashBridge-dashboard).
5. [Сохраните изображение или подготовьте сообщение](https://github.com/Phuoctonge/DashBridge/wiki/Screenshots-and-reports).
6. [Соберите много изображений в ZIP](https://github.com/Phuoctonge/DashBridge/wiki/Batch).

Если результат отличается от ожидаемого, откройте [«Решение проблем»](https://github.com/Phuoctonge/DashBridge/wiki/Troubleshooting).

## Справочники

| Раздел | Содержание |
|---|---|
| [Общие настройки](https://github.com/Phuoctonge/DashBridge/wiki/Settings-reference) | Подключения, модули, значения по умолчанию и сохранение |
| [Grafana в меню расширения](https://github.com/Phuoctonge/DashBridge/wiki/Popup-Grafana) | Ссылки на дашборды, массовый сбор и служебные кнопки |
| [Метрики CPU, RAM и Load](https://github.com/Phuoctonge/DashBridge/wiki/Metric-recognition) | Распознавание панелей, исходные данные, формулы и анализ |
| [Настройки графика](https://github.com/Phuoctonge/DashBridge/wiki/Panel-reference) | Внешний вид, преобразования, фильтры, пороги и серии |
| [Управление дашбордом](https://github.com/Phuoctonge/DashBridge/wiki/Dashboard-reference) | Профили, карточки, время, обновление и переменные |
| [Настройки сообщения и SLA](https://github.com/Phuoctonge/DashBridge/wiki/Report-reference) | Шаблоны, расчёты SLA, подстановки и коллаж |
| [Параметры Batch и Series](https://github.com/Phuoctonge/DashBridge/wiki/Batch-reference) | Выбор панелей, интервалы, правила и обработка ошибок |
| [Диагностика Grafana](https://github.com/Phuoctonge/DashBridge/wiki/Diagnostic-tools) | Выбор проверок, статусы и экспорт результатов |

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
