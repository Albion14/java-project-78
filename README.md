# Валидатор данных (Java)

[![hexlet-check](https://github.com/Albion14/java-project-78/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/Albion14/java-project-78/actions)

[![CI](https://img.shields.io/github/actions/workflow/status/Albion14/java-project-78/ci.yml?branch=main&label=CI)](https://github.com/Albion14/java-project-78/actions/workflows/ci.yml)

Создание собственной библиотеки для проверки корректности (валидации) данных – отличный способ прокачать навыки проектирования кода, в особенности, объектно-ориентированной архитектуры. Создание правильных иерархий классов, расширяемая архитектура, применение принципов SOLID, использование fluent-интерфейса – все это предстоит делать в проекте

Учебный проект Хекслета: https://ru.hexlet.io/programs/java
Как это должно работать: https://asciinema.org/a/NtQ6xBownxYFN2H8WEffvtcS1

## Стек

- Java

## Установка

Для работы с проектом необходима Java 21 или выше.

Клонируйте репозиторий:

```bash
git clone https://github.com/Albion14/java-project-78.git
cd java-project-78
```

Перейдите в каталог приложения:

```bash
cd app
```

Запустите тесты:

```bash
./gradlew test
```

В Windows PowerShell используйте:

```powershell
.\gradlew.bat test
```

## Использование

Создайте экземпляр валидатора и выберите нужную схему:

```java
import hexlet.code.Validator;

var validator = new Validator();

// Валидация строк
var stringSchema = validator.string()
        .required()
        .minLength(3);

System.out.println(stringSchema.isValid("Java")); // true
System.out.println(stringSchema.isValid("Go"));   // false

// Валидация чисел
var numberSchema = validator.number()
        .positive()
        .range(1, 100);

System.out.println(numberSchema.isValid(50));  // true
System.out.println(numberSchema.isValid(-10)); // false
```

### Библиотека также поддерживает валидацию Map-объектов с помощью `map()`, `sizeof()` и `shape()`.

---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
