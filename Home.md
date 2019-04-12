Welcome to the rdf-scheme-editor-server wiki!

# Лаб №1 Основы IDE
1. Установить Eclipse с помощью Eclipse Installer
2. Изучить работу с Java кодом в среде Eclipse

# Лаб №2 Разработать компонент RDF4J

# Лаб №3
1. Прочитать руководство, прокликать раздел 8 в туториале https://www.vogella.com/tutorials/JUnit/article.html В результате прокликивания: создать тестируемый класс, создать JUnit 4 тест, запустить и поиследовать работу
2. Склонировать (или спулить) репозиторий https://github.com/agentlab/rdf-scheme-editor-server.git
3. Импортировать как Maven проект
4. Добавить зависимости JUnit в pom.xml
5. Проверить, что в зависимостях rdf4j версии 2.5.0
6. Создать пустой JUnit тест и запустить его в Eclipse IDE
7. Создать два юнит-теста (на корректные и некорректные добавляемые данные) по коду примера https://github.com/eclipse/rdf4j-doc/blob/master/doc/programming/05-custom-sails.adoc#validation-with-shacl

3 JUnit и Maven
1. Настроить сборку и прогон теста с помощью maven.
2. Запустить сборку проекта с прогоном JUnit тестов и убедиться, что тесты прогоняются
3. Внести ошибку в юнит-тест (чтобы он выполнялся неуспешно) и посмотреть, что будет при запуске прогона JUnit теста в maven из консоли

# Лаб №4 Разработать связь с сервером

Компонент React работает с сервером

# Лаб 5 Взаимодействие React компонентов. Хуки, состояния, контексты. Композиция React компонентов.

1. Изучить документацию на React Hooks API
* https://reactjs.org/docs/hooks-intro.html
* https://reactjs.org/docs/hooks-overview.html

2. Изучить пример Repositories.stories.js

3. Разработать получение данных с сервера agentlab.ru для компонента из components/ContextInRepository.stories.js
* пример того, как должна выглядеть форма https://agentlab.ru/rdf4j-workbench/repositories/reqs/contexts
* API сервера по получению списка контекстов http://docs.rdf4j.org/rest-api/#_context_list

# Лаб 6 Тестирование взаимодействующих React компонентов

# Лаб 7 Динамическая модульность

# Лаб 8 Тестирование динамических модулей и системное тестирование
