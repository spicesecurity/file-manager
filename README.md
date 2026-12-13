# Файловый менеджер (Java / JavaFX / Gradle)

Курсовая работа по дисциплине **«Разработка защищенных сетевых приложений»**  
Тема: **«Базовая Java. Разработка файлового менеджера»**  
Выполнил: **Михайлов Даниил Антонович**, группа **ИБТС-2511** (СПбГУТ)  
Преподаватель: **Шариков П. И.**

## Возможности приложения

- **Двухпанельный графический интерфейс на JavaFX** — независимая навигация по каталогам и дискам в левой и правой панелях, контекстное меню и горячие клавиши (`F5`, `F7`, `F2`, `Del`, `Ctrl+R`).
- **Отображение занимаемого объема каждого файла в папке** — человекочитаемый формат (`Б`, `КБ`, `МБ`, `ГБ`), точный размер в байтах во всплывающей подсказке и окне свойств, корректная числовая сортировка столбца «Объем», суммарный объем файлов в текущей папке и рекурсивный подсчет объема подкаталогов.
- **Копирование выбранного файла в другую директорию** — копирование в каталог противоположной панели (`F5`) либо в произвольную директорию через системный диалог выбора папки, буферизованный перенос через временный `.tmp`-файл, проверка свободного места, защита от самокопирования, разрешение конфликтов имен (`Перезаписать`, `Сохранить копию`, `Пропустить`) и проверка целостности копии по **SHA-256**.
- **Консольный режим работы из JAR** — команды `--list`, `--copy` и `--help` для быстрой работы и автоматизации из терминала.
- **Java Stream API** — потоковое сканирование каталогов, фильтрация по имени/расширению, подсчет суммарного объема и поиск наиболее крупных файлов.
- **Логирование Apache Log4j 2** — одновременный вывод в консоль (`INFO` и выше) и в ротируемый файл `logs/file-manager.log` (`DEBUG` и выше).
- **Модульные тесты JUnit 5** — 21 тест, покрывающий позитивные и негативные сценарии работы всех сервисов и утилит.
- **Документация JavaDoc** — 100% покрытие всех классов, конструкторов и методов (включая `private`), сгенерированное в HTML (`docs/javadoc/index.html`).

## Требования к окружению

- **JDK 17** или выше (проверено на JDK 17–25).
- Сборщик **Gradle** устанавливать вручную не требуется — проект включает Gradle Wrapper (`gradlew.bat` / `gradlew`).

## Сборка и тестирование

```bash
# Запуск модульных тестов JUnit 5, сборка исполняемого JAR и генерация HTML JavaDoc
./gradlew clean test shadowJar javadoc
```

В Windows (PowerShell / cmd):

```powershell
.\gradlew.bat clean test shadowJar javadoc
```

Результаты сборки:
- Исполняемый JAR-архив: `build/libs/file-manager-1.0.0.jar`
- HTML-документация JavaDoc: `docs/javadoc/index.html`
- Журнал событий Log4j 2 (создается при запуске): `logs/file-manager.log`

## Запуск исполняемого JAR из консоли

```bash
# Запуск графического интерфейса JavaFX (опционально можно указать стартовые каталоги панелей)
java -jar build/libs/file-manager-1.0.0.jar
java -jar build/libs/file-manager-1.0.0.jar D:\work\docs D:\work\backup

# Просмотр файлов и занимаемого ими объема из консоли
java -jar build/libs/file-manager-1.0.0.jar --list D:\work\docs

# Копирование выбранного файла в другую директорию с проверкой SHA-256
java -jar build/libs/file-manager-1.0.0.jar --copy D:\work\docs\spec.pdf D:\work\backup
java -jar build/libs/file-manager-1.0.0.jar --copy D:\work\docs\spec.pdf D:\work\backup --rename

# Справка по ключам командной строки
java -jar build/libs/file-manager-1.0.0.jar --help
```

## Структура проекта

```text
├── build.gradle                     # Конфигурация Gradle, зависимостей, Shadow JAR и JavaDoc
├── settings.gradle                  # Имя проекта
├── gradlew / gradlew.bat            # Gradle Wrapper
├── docs/javadoc/                    # Сгенерированная HTML-документация JavaDoc
├── src/main/java/ru/ibts/filemanager/
│   ├── FileManagerLauncher.java     # Точка входа исполняемого JAR
│   ├── ConsoleCliRunner.java        # Консольный режим (--list, --copy, --help)
│   ├── model/                       # FileEntry, DirectorySummary, CopyRequest, CopyResult, OverwritePolicy, FileOperationException
│   ├── service/                     # FileSystemOperations, LocalFileSystemService, FileCopyService, FileIntegrityService
│   ├── util/                        # FileSizeFormatter, PathValidator, DateTimeFormatterUtil
│   └── ui/                          # FileManagerGuiApp, FileManagerController, DirectoryPane, DialogFactory
├── src/main/resources/
│   ├── log4j2.xml                   # Конфигурация Log4j 2 (консоль + файл с ротацией)
│   └── styles/file-manager.css      # Таблица стилей JavaFX
└── src/test/java/ru/ibts/filemanager/
    └── ...                          # Модульные тесты JUnit 5 (21 тест)
```
