1. Kotlin Core & Idiomatic Code
   Property Delegation: ReadWriteProperty, by lazy, Delegates.observable, создание своего делегата.

In-place functions: let, run, with, apply, also (различия и кейсы).

Generics Deep Dive: Variance (in, out), Type Projections, reified типы (через inline).

Sealed Hierarchies: Использование sealed class и sealed interface для моделирования состояний (Algebraic Data Types).

Operator Overloading: Реализация арифметических операторов, get/set, invoke.

Destructuring Declarations: Реализация componentN() для своих классов.

Type Aliases & Inline Classes: Использование value class для оптимизации производительности.

2. Functional Programming (Standard & Arrow)
   Higher-Order Functions: Функции как параметры и возвращаемые значения.

Lambdas with Receiver: Создание типобезопасных билдеров (Type-safe builders).

Collections DSL: sequences (ленивые вычисления) vs lists.

Library: Arrow: * Either для обработки ошибок без исключений.

Option и Typed Errors.

Validated для работы с формами.

3. Coroutines & Flow (Concurrency)
   Coroutine Context & Dispatchers: Переключение потоков, Job, SupervisorJob.

Structured Concurrency: Обработка исключений, CoroutineExceptionHandler, coroutineScope vs supervisorScope.

Channels: Channel, ReceiveChannel, SendChannel (разные типы буферов).

Cold Streams (Flow): Операторы map, filter, transform, combine, zip.

Hot Streams: StateFlow и SharedFlow (реализация паттерна Observer).

Flow Lifecycle: onStart, onCompletion, retry, catch.

4. Serialization & Data
   Library: kotlinx.serialization:

JSON parsing/encoding.

Polymorphic serialization (сериализация sealed-классов).

Работа с Protocol Buffers или CBOR.

Library: Config4k: Работа с конфигурационными файлами (HOCON) в стиле Kotlin.

5. Networking (Ktor & HTTP)
   Library: Ktor Client:

Настройка Multiplatform клиента.

Logging & ContentNegotiation (Plugins).

Auth (Bear tokens, Basic).

WebSockets (Client-side).

6. Database & Persistence (SQL)
   Library: Exposed:

SQL DSL (написание запросов как на Kotlin).

DAO (Data Access Object) API.

Library: SQLDelight: Генерация типобезопасного кода из SQL-запросов (актуально для KMP).

7. Dependency Injection
   Library: Koin: Легковесный DI (Modules, Scopes, Injection in constructor).

Library: Kotlin Inject: Compile-time DI (аналог Dagger для чистого Kotlin/KMP).

8. Metaprogramming & Tooling
   Kotlin Symbol Processing (KSP): Написание простого процессора аннотаций (вместо KAPT).

Reflection: Анализ классов в рантайме через kotlin-reflect.

Custom DSLs: Создание своего мини-языка (например, для генерации HTML или конфигов).

9. Testing (Modern Stack)
   Library: Kotest:

Разные стили тестов (StringSpec, BehaviorSpec).

Property-based testing.

Library: MockK: Создание моков для final классов и coroutines.

Library: Turbine: Тестирование Flow.

10. AI & LLM Integration (Твой текущий стек)
    Library: LangChain4j: Интеграция с LLM (OpenAI, Gemini) на JVM.

Library: OpenAI-Kotlin: Multiplatform клиент для OpenAI.

Library: Kotlin Kernel for Jupyter: Попробуй оформить некоторые примеры как интерактивные ноутбуки.