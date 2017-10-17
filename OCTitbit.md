== OCTitbit ==
...for developer, by developer.
\\\\
Java API для 1C v8.x (Integration framework)
\\\\
Java библиотека для работы с платформой [[http://v8.1c.ru/overview/IntegrationCOM.htm|1С Enterprise v8 по протоколу COM\DCOM]].
\\
\\ 
**Основные функции**
* Функции глобального контекста (начиная от получения имени пользователя сессии и заканчивая работой с XML и XDTO)
* Работа со стандартными объектами: документы (включая запись в различных режимах), справочники, перечисления, константы, регистры, пользователи и т.д.
* Получение и работа с метаданными конфигурации: типы объектов, их свойства, связи.
* Встроенные объекты платформы: простые типы(приведение к java-типам), массивы, структуры, списки значений, "деревья" значений и прочее
* Выполнение и обработка запросов 1С: запросы, наборы запросов (batch-запросы), обход курсора, иерархический обход, метаданные запросов, запросы с параметрами и т.д.
* "Штатная" работа с XML и XDTO: фабрики, сериализаторы, сериализация/десериализация объектов 1С, загрузка/выгрузка XSD схем, работа с типами и значениями XML\XDTO и т.д.
* Получение журнала регистрации (EventLog) включая полный набор фильтров (тип события, объекта, дата начала и конца выборки и т.д.)
* Обращение к внешним модулям и их функциям.
* Поддержка штатного механизма транзакций 1С.
* Поддержка работы с файловыми и серверными версиями 1С.
* Поддержка доменной аутентификации для DCOM (для 1С только аутентификация платформы).
* Работа с СКД (incubation)
* JDBC оболочка при работе с запросами (optional package)
* Apache Camel Components для XDTO и EventLog (incubation)
* JAX-RS (incubation).
* Apache Cassandra bi-directional exchange (idea)
\\
\\
Особенности: \\
* Абсолютная кроссплатформенность (не содержит ни dll, ни прочих "вредных" платформенных артефактов) и отсутствие необходимости в модификации конфигурации 1С (без написания кода на 1С). 
Для взаимодействия через COM\DCOM используется open-source библиотека [[http://www.j-interop.org/|J-Interop]].
* Библиотека не привязана к конкретной конфигурации 1С. Она работает с платформой и ее объектами.

**Факты проекта:**
* Начало проекта: конец лета 2010
* Разработчики: [[http://ru.linkedin.com/pub/igor-konovalov/30/276/646|Игорь Коновалов]]
* Использование pure-java библиотеки для взаимодействия через DCOM - [[http://www.j-interop.org/|J-Interop]].
* [[javadoc/index.html|Core API]] к 1С находится в постоянной разработке\модернизации
* Библиотека НЕ реализует и НЕ заменяет функционал платформы и конфигураций 1С, она предоставляет к ним доступ из java стандартными для платформы методами (в данном случае DCOM).
* JRE 1.5 (версии библиотеки ниже 0.3.0 использовали JRE 1.6)
* Более 300 интерфейсных объектов платформы 1С (включая метаданные, XDTO и базовые объекты).
* На данный момент (январь 2011) реализован [[http://en.wikipedia.org/wiki/JDBC_driver|JDBC драйвер (Type4)]] максимально приближенный к JDBC2.0 (включая basic DataSource). Работает через платформу 1С и не имеет доступа к базе данных напрямую.
* Реализован прототип компонента [[http://camel.apache.org/|Apache Camel]] для мониторинга [[http://ru.wikipedia.org/wiki/CRUD|CRUD-действий]] над объектами 1С 
* Созданы прототипы [[http://en.wikipedia.org/wiki/JAX-RS|JAX-RS]] ресурсных классов для EventLog + объектов данных (документы, справочники и т.д.). Стек [[http://jersey.java.net/|Jersey (Reference Implementation)]].
\\\\
----

**Getting started: **
* [[ocapp-arch|Анатомия OCApp]]
* [[sample-list|Примеры]]
* Eclipse integration: [[samplej4|Подключение jdbc драйвера OCTitbit-JDBC к Eclipse]]
* [[javadoc/index.html|Javadoc]] 0.5.3 (ВАЖНО! Описание классов и методов доступа к 1С взято из help-а к 1С) | [[javadoc.zip|download zip]]
* [[http://j-integra.intrinsyc.com/support/com/doc/#remoteaccess.html|Настройка DCOM с сайта J-Integra]]
* [[http://www.j-interop.org/faq.html|J-Interop FAQ]]
* [[https://sourceforge.net/projects/j-interop/forums/forum/840678|J-Interop configuraton forum]]
* Latest changeset <<changeset tip>>
* [[download|Downloads]]

----
**Дополнительные ресурсы**
* [[http://octitbit.2284210.n4.nabble.com/|OCTitbit forum at Nabble]]
* [[http://www.interprocom.ru/support/good_info/descr.html?module=338&id=84|Описание решения на сайте InterProCom]].
* [[Servlet.pdf|Core+JDBC в web-контейнере]] (статья с [[http://interprocom.ru|interprocom]])
* [[MQBroker.pdf|Core+JDBC в JavaCompute node в IBM WebSphere Message Broker]] (статья с [[http://interprocom.ru|interprocom]])
* [[http://twitter.com/IgorKonovalov|Twitter with changeset's message]]
\\
\\
igor_konovalov@mail.ru and my [[http://ru.linkedin.com/pub/igor-konovalov/30/276/646|LinkedIn]]
\\
