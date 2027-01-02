# 🚀 Daily C# / ASP.NET & React Q&A

Добро пожаловать в ежедневную базу знаний по **C#, ASP.NET Core и React**! 
Каждый день здесь автоматически публикуется новый разбор реального вопроса с собеседований.

---

## 📌 Вопрос Дня (День 166 — 2027-01-02)

### 🏷️ Тема: `ASP.NET Core`
### ❓ В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?

#### 💡 Ответ и разбор:
В встроенном DI контейнере ASP.NET Core есть три основных времени жизни (Lifetime):

1. **Transient (`AddTransient`)**:
   * Экземпляр создается **каждый раз**, когда запрашивается из контейнера.
   * Используется для легких сервисов без состояния (stateless).

2. **Scoped (`AddScoped`)**:
   * Экземпляр создается **один раз на каждый HTTP-запрос** (в рамках одного Scope).
   * Подходит для сервисов, хранящих состояние в рамках запроса, например, `DbContext` в EF Core.

3. **Singleton (`AddSingleton`)**:
   * Экземпляр создается **один раз** при первом обращении и живет всё время работы приложения.
   * Используется для кэшей, синглтон-конфигураций или сервисов с тяжелой инициализацией.

```csharp
builder.Services.AddTransient<IMyTransientService, MyTransientService>();
builder.Services.AddScoped<IMyScopedService, MyScopedService>();
builder.Services.AddSingleton<IMySingletonService, MySingletonService>();
```

---

## 📚 Архив пройденных вопросов

| День | Тема | Вопрос |
|---|---|---|
| День 001 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-001.md) |
| День 002 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-002.md) |
| День 003 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-003.md) |
| День 004 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-004.md) |
| День 005 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-005.md) |
| День 006 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-006.md) |
| День 007 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-007.md) |
| День 008 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-008.md) |
| День 009 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-009.md) |
| День 010 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-010.md) |
| День 011 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-011.md) |
| День 012 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-012.md) |
| День 013 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-013.md) |
| День 014 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-014.md) |
| День 015 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-015.md) |
| День 016 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-016.md) |
| День 017 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-017.md) |
| День 018 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-018.md) |
| День 019 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-019.md) |
| День 020 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-020.md) |
| День 021 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-021.md) |
| День 022 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-022.md) |
| День 023 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-023.md) |
| День 024 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-024.md) |
| День 025 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-025.md) |
| День 026 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-026.md) |
| День 027 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-027.md) |
| День 028 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-028.md) |
| День 029 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-029.md) |
| День 030 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-030.md) |
| День 031 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-031.md) |
| День 032 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-032.md) |
| День 033 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-033.md) |
| День 034 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-034.md) |
| День 035 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-035.md) |
| День 036 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-036.md) |
| День 037 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-037.md) |
| День 038 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-038.md) |
| День 039 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-039.md) |
| День 040 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-040.md) |
| День 041 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-041.md) |
| День 042 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-042.md) |
| День 043 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-043.md) |
| День 044 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-044.md) |
| День 045 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-045.md) |
| День 046 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-046.md) |
| День 047 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-047.md) |
| День 048 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-048.md) |
| День 049 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-049.md) |
| День 050 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-050.md) |
| День 051 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-051.md) |
| День 052 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-052.md) |
| День 053 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-053.md) |
| День 054 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-054.md) |
| День 055 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-055.md) |
| День 056 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-056.md) |
| День 057 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-057.md) |
| День 058 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-058.md) |
| День 059 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-059.md) |
| День 060 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-060.md) |
| День 061 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-061.md) |
| День 062 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-062.md) |
| День 063 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-063.md) |
| День 064 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-064.md) |
| День 065 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-065.md) |
| День 066 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-066.md) |
| День 067 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-067.md) |
| День 068 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-068.md) |
| День 069 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-069.md) |
| День 070 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-070.md) |
| День 071 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-071.md) |
| День 072 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-072.md) |
| День 073 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-073.md) |
| День 074 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-074.md) |
| День 075 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-075.md) |
| День 076 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-076.md) |
| День 077 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-077.md) |
| День 078 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-078.md) |
| День 079 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-079.md) |
| День 080 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-080.md) |
| День 081 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-081.md) |
| День 082 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-082.md) |
| День 083 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-083.md) |
| День 084 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-084.md) |
| День 085 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-085.md) |
| День 086 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-086.md) |
| День 087 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-087.md) |
| День 088 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-088.md) |
| День 089 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-089.md) |
| День 090 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-090.md) |
| День 091 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-091.md) |
| День 092 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-092.md) |
| День 093 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-093.md) |
| День 094 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-094.md) |
| День 095 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-095.md) |
| День 096 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-096.md) |
| День 097 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-097.md) |
| День 098 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-098.md) |
| День 099 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-099.md) |
| День 100 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-100.md) |
| День 101 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-101.md) |
| День 102 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-102.md) |
| День 103 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-103.md) |
| День 104 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-104.md) |
| День 105 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-105.md) |
| День 106 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-106.md) |
| День 107 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-107.md) |
| День 108 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-108.md) |
| День 109 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-109.md) |
| День 110 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-110.md) |
| День 111 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-111.md) |
| День 112 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-112.md) |
| День 113 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-113.md) |
| День 114 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-114.md) |
| День 115 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-115.md) |
| День 116 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-116.md) |
| День 117 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-117.md) |
| День 118 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-118.md) |
| День 119 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-119.md) |
| День 120 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-120.md) |
| День 121 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-121.md) |
| День 122 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-122.md) |
| День 123 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-123.md) |
| День 124 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-124.md) |
| День 125 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-125.md) |
| День 126 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-126.md) |
| День 127 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-127.md) |
| День 128 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-128.md) |
| День 129 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-129.md) |
| День 130 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-130.md) |
| День 131 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-131.md) |
| День 132 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-132.md) |
| День 133 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-133.md) |
| День 134 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-134.md) |
| День 135 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-135.md) |
| День 136 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-136.md) |
| День 137 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-137.md) |
| День 138 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-138.md) |
| День 139 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-139.md) |
| День 140 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-140.md) |
| День 141 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-141.md) |
| День 142 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-142.md) |
| День 143 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-143.md) |
| День 144 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-144.md) |
| День 145 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-145.md) |
| День 146 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-146.md) |
| День 147 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-147.md) |
| День 148 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-148.md) |
| День 149 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-149.md) |
| День 150 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-150.md) |
| День 151 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-151.md) |
| День 152 | `React` | [Зачем нужен хук `useEffect` и как работает его массив зависимостей?](questions/day-152.md) |
| День 153 | `C# / EF Core` | [В чем ключевая разница между `IEnumerable<T>` и `IQueryable<T>`?](questions/day-153.md) |
| День 154 | `React / TypeScript` | [Что такое Virtual DOM в React и как работает алгоритм Reconciliation (Diffing)?](questions/day-154.md) |
| День 155 | `ASP.NET Core` | [Что такое Middleware в ASP.NET Core и как работает конвейер обработки запроса (Pipeline)?](questions/day-155.md) |
| День 156 | `C#` | [Как работают `async` и `await` под капотом в C#?](questions/day-156.md) |
| День 157 | `React` | [В чем разница между `useMemo` и `useCallback`?](questions/day-157.md) |
| День 158 | `ASP.NET Core / Security` | [Как устроена JWT (JSON Web Token) аутентификация?](questions/day-158.md) |
| День 159 | `EF Core` | [Что такое проблема N+1 запросов в EF Core и как её избежать?](questions/day-159.md) |
| День 160 | `React / State` | [В чем разница между Redux Toolkit, TanStack Query (React Query) и Zustand?](questions/day-160.md) |
| День 161 | `C#` | [Что такое Value Types (типы значений) и Reference Types (ссылочные типы)? ГДЕ они хранятся?](questions/day-161.md) |
| День 162 | `ASP.NET Core` | [Что такое SignalR и когда его следует использовать?](questions/day-162.md) |
| День 163 | `React` | [Что такое React StrictMode и почему компоненты рендерятся дважды в разработке?](questions/day-163.md) |
| День 164 | `ASP.NET Core / Architecture` | [Что такое паттерн CQRS и библиотека MediatR?](questions/day-164.md) |
| День 165 | `TypeScript` | [В чем разница между `type` и `interface` в TypeScript?](questions/day-165.md) |
| День 166 | `ASP.NET Core` | [В чем разница между Transient, Scoped и Singleton временно́й жизнью сервисов в Dependency Injection?](questions/day-166.md) |

---

*Автоматически обновляется через GitHub Actions каждый день в 06:00 UTC.*
