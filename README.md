# 📅 MyDaySchedule

---

## 🇷🇺 Русский

**MyDaySchedule** — настраиваемое Android-приложение для школьного расписания, календаря задач, оповещений, шпаргалок, чтения PDF, мини-игр и кастомизации интерфейса. Работает в режиме **offline-first**, с поддержкой погоды по координатам, пользовательского словаря и автоматической сборки APK через GitHub Actions[cite: 12].

### ✨ Основные возможности

* **Навигация и локализация (`MainActivity`, `res/menu/drawer.xml`, `menu_strings.xml`, `values-uk`, `values-en`)**
  * Боковое меню навигации, переключаемые языки интерфейса (русский, украинский, английский) и тёмная тема (`values-night`)[cite: 12].
* **Расписание и главная (`HomeFragment`, `Lesson`, `LessonAdapter`, `ScheduleStore`, `NextWidget`)**
  * Ведение расписания уроков, виджет ближайшего события (`NextWidget`) и экран обратного отсчёта (`CountdownActivity`)[cite: 12].
* **Календарь и задачи (`CalendarFragment`, `Task`, `TaskStore`)**
  * Планирование дел и домашних заданий по датам и отметка выполнения[cite: 12].
* **Оповещения и напоминания (`AlertsFragment`, `AlertScheduler`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper`, `NotifLog`)**
  * Настройка уведомлений, автоматическое восстановление после перезагрузки устройства и журнал оповещений[cite: 12].
* **Погода и визуальные эффекты (`WeatherRepo`, `SnowView`, `Look`, `Prefs`)**
  * Получение погоды по координатам, эффекты осадков (`SnowView`), настройка внешнего вида (`Look`) и сохранение параметров (`Prefs`)[cite: 12].
* **Учёба, шпаргалки и PDF (`StudyFragment`, `TrainFragment`, `HelpFragment`, `PdfFragment`, `PhotoUtil`, `assets/study.txt`)**
  * Учебные материалы и тренажёры (`StudyFragment`, `TrainFragment`, `study.txt`), справочник помощи (`HelpFragment`), работа с фото (`PhotoUtil`) и просмотр PDF-файлов (`PdfFragment`)[cite: 12].
* **Мини-игры и словарь (`GameFragment`, `GameView`, `ArcadeFragment`, `ArcadeView`, `Dict`)**
  * Аркадные мини-игры (`GameView`, `ArcadeView`) и словарь/замены текстов (`Dict`)[cite: 12].

### 🛠️ Сборка через GitHub Actions

1. Загрузите файлы проекта или архив `MyDaySchedule-all.zip` в репозиторий[cite: 12].
2. Запустите workflow сборки через Gradle (`assembleDebug`) во вкладке **Actions** (или дождитесь автоматического запуска при пуше).
3. Скачайте готовый APK из раздела **Artifacts** на странице успешного запуска и установите его на устройство Android.

---

## 🇬🇧 English

**MyDaySchedule** is a customizable Android app for school schedules, task calendars, alerts, study guides, PDF reading, mini-games, and interface customization. Built **offline-first**, with coordinate-based weather, custom dictionary support, and automated APK builds via GitHub Actions[cite: 12].

### ✨ Key Features

* **Navigation & Localization (`MainActivity`, `res/menu/drawer.xml`, `menu_strings.xml`, `values-uk`, `values-en`)**
  * Navigation drawer, multi-language support (Russian, Ukrainian, English), and night theme resources (`values-night`)[cite: 12].
* **Schedule & Home (`HomeFragment`, `Lesson`, `LessonAdapter`, `ScheduleStore`, `NextWidget`)**
  * Class schedule management, upcoming schedule widget (`NextWidget`), and countdown screen (`CountdownActivity`)[cite: 12].
* **Calendar & Tasks (`CalendarFragment`, `Task`, `TaskStore`)**
  * Date-based tasks and homework tracking with completion states[cite: 12].
* **Alerts & Reminders (`AlertsFragment`, `AlertScheduler`, `AlarmReceiver`, `BootReceiver`, `NotificationHelper`, `NotifLog`)**
  * Scheduled reminders, rescheduling after device reboot, and a notification log[cite: 12].
* **Weather & Visual Effects (`WeatherRepo`, `SnowView`, `Look`, `Prefs`)**
  * Weather lookup by coordinates, precipitation effects (`SnowView`), visual styling (`Look`), and persistent settings (`Prefs`)[cite: 12].
* **Study, Help & PDF (`StudyFragment`, `TrainFragment`, `HelpFragment`, `PdfFragment`, `PhotoUtil`, `assets/study.txt`)**
  * Study screens and practice (`StudyFragment`, `TrainFragment`, `study.txt`), help sections (`HelpFragment`), photo utilities (`PhotoUtil`), and PDF viewing (`PdfFragment`)[cite: 12].
* **Mini-Games & Dictionary (`GameFragment`, `GameView`, `ArcadeFragment`, `ArcadeView`, `Dict`)**
  * Arcade mini-game views (`GameView`, `ArcadeView`) and custom text/dictionary mapping (`Dict`)[cite: 12].

### 🛠️ Building with GitHub Actions

1. Push the project files or `MyDaySchedule-all.zip` to your repository[cite: 12].
2. Run the Gradle build workflow (`assembleDebug`) from the **Actions** tab (or let it trigger automatically on push).
3. Download the built APK from the **Artifacts** section of the completed workflow run and install it on your Android device.
