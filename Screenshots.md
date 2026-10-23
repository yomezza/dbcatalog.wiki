# Галерея экранов

[Главная](Home) / Справка

Настоящая Linux x64 сборка CatalogDB, запущенная в Debian 13 под Xvfb с GTK 3, WebKitGTK 4.1 и PostgreSQL 17. Основные экраны — **0.10.0**, диагностика — **0.11.0**, компактная рабочая область — **0.12.0**. Дата съёмки — 23 октября 2026 года; размер окна — 1440 × 1000.

Все названия, организации и записи вымышлены. Диапазон `192.0.2.0/24` предназначен для документации. Реальные данные пользователя и его реквизиты при съёмке не использовались. Интерфейс работал с настоящим Go backend и отдельной демонстрационной схемой PostgreSQL.

## 1. Общий каталог

Слева — меню, сверху — количества, в центре — свёрнутое дерево. Щелчок по объекту открывает карточку справа. [Как пользоваться](Catalog-and-search).

![Главный экран CatalogDB](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/01-catalog.png)

## 2. Карточка БД и ветка Oracle

У обычной БД путь проходит через экземпляр; Oracle SID собраны непосредственно под сервером. В карточке видны состояние, сопровождение и политика РК. [Создать такие записи](First-catalog).

![Дерево и карточка БД](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/02-database-card.png)

## 3. Политики резервного копирования

Общие назначения и параметры РК. [Инструкция](Backup-policies).

![Политики РК](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/03-backup-policies.png)

## 4. Статистика

Распределения по сведениям демонстрационного каталога. [Как читать показатели](Notifications-and-quality#статистика).

![Статистика](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/04-statistics.png)

## 5. Вложения и инструкции

Общие документы конкретного объекта. [Добавление и скачивание](Attachments-and-instructions).

![Документы объекта](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/05-attachments.png)

## 6. Редактор инструкции

Редактируемые разделы будущего DOCX. [Пример заполнения](Attachments-and-instructions#пример-инструкция-подключения-к-учебной-бд).

![Редактирование инструкции](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/06-instruction-editor.png)

## 7. Версии записи

Сохранённые состояния, авторы и действия. [Просмотр и возврат](History-and-versions).

![Версии карточки](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/07-record-versions.png)

## 8. Журнал аудита

Общие события каталога для администратора. [Работа с аудитом](History-and-versions#журнал-аудита-и-подробнее).

![Журнал аудита](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/08-audit.png)

## 9. Подробности события

Отдельное окно с деталями и переходами к истории объекта.

![Подробности события](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/09-audit-details.png)

## 10. Диагностика

Состояние приложения, PostgreSQL, миграций и системных интеграций; доступно до входа. [Решение проблем](Troubleshooting).

![Диагностика приложения](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/10-diagnostics.png)

## 11. Компактная рабочая область

Панель занимает 72 px, карточке доступно больше места. Вид сохраняется после перезапуска. [Управление панелью](Catalog-and-search#компактная-рабочая-область).

![Компактная панель навигации](https://raw.githubusercontent.com/wiki/yomezza/dbcatalog/assets/screenshots/11-compact-sidebar.png)

[← Главная](Home) · [Скачать приложение](https://github.com/yomezza/dbcatalog/releases)
