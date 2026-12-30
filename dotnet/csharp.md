---
title: C# coding standards for agents
updated: 2026-12-30
area: standards
source: claude
status: current
---

# C# coding standards for agents

The rules every coding agent follows when writing C# for Christopher's personal (Drainwave) projects, and only for C#: other languages follow their own folder (see [principles.md](../principles.md)). Christopher set them in interviews on 2026-11-07; agents follow every rule here without asking. Where a rule was Claude's pick, it says so. How work moves between roles (planner, implementer, reviewer) is in [agent-workflow.md](../agent-workflow.md).

> [!note]
> These are for personal projects only. Nothing here comes from, or applies to, Farm Credit Mid-America code.

## Platform and dependencies

- **Target the latest .NET LTS release, always.** Today that is .NET 10 (`net10.0`). When a newer LTS ships, new projects move to it; existing projects move when next touched.
- **Libraries ship with no third-party dependencies.** A reusable library (anything another project or NuGet consumer references) uses only the .NET runtime, the BCL and Microsoft first-party `Microsoft.Extensions.*` packages. If something is missing, build it in-house.
- **Apps may use a third-party package only when it gives real value** over what .NET already has. Dapper is the approved data-access choice. For anything else, the agent writes down in the PR or log what the package gives that the framework doesn't.
- **Test projects** may use third-party packages freely; they don't ship.
- Root namespace and assembly prefix: `Drainwave.<Product>`, matching the product's own casing (e.g. `Drainwave.PetriDish`). Repo names are lowercase without the prefix (`petridish`).

## Language and style

| Topic | Rule |
|---|---|
| `var` | **Always** use `var` for locals. |
| Namespaces | File-scoped (`namespace Drainwave.PetriDish.Domain;`). |
| Nullable reference types | Enabled in every project; nullable warnings are **errors**. |
| Files | **One type per file**, named after the type. |
| Size | **Many small classes**, each with one job. A guideline, not a hard limit: about **200 lines at most** (Christopher, 2026-11-11). A type past that, or one you have to scroll to understand, is probably two types; split it rather than grow it. Small types also keep stories small (see agent-workflow.md). |
| Partial classes | **Always avoid.** Never split a type across files with `partial` to get under the size guideline; split it into separate types instead. **No source generators by default** (`[GeneratedRegex]`, `[LoggerMessage]`, `JsonSerializerContext`): use a `private static readonly Regex` and the normal serializer, since the generators only pay off for Native AOT or trimmed publishing or a measured hot path. Use `partial` only when there is a very good reason (a generator you do need), and put a comment on the declaration saying why. No comment, no `partial`. |
| Classes | **`sealed` by default**; unsealed only when designed for inheritance. |
| Visibility | **`internal` by default**; `public` only when another project needs the type or member. |
| Access modifiers | **Always explicit**, even where it's the default (`private readonly ...`). |
| Constructors | Primary constructors for classes that take dependencies. Parameters are `camelCase`, **never** with an underscore. Use the parameter directly; don't copy it into a field. |
| Private fields | `_camelCase`. |
| DTOs | `record`, with primitive properties only. |
| Value objects | `sealed record`; see [Value objects](#value-objects). |
| Fluent syntax and builders | **Preferred** for building and configuring objects (chained calls, builders, test-data builders), as long as they read naturally. Don't invent one for a type with two properties. |
| Collection expressions | **Avoid.** Write `new List<int> { 1, 2, 3 }`, not `[1, 2, 3]`. |
| Braces | Optional for a single-line `if`; required everywhere else. |
| Returns | **Prefer a single `return`** per method; build up a result instead of returning early. Throwing on invalid arguments at the top is fine. |
| Branching | Switch expressions and pattern matching over `if`/`else` chains. |
| Magic strings and numbers | **None.** Every literal with meaning is a named constant; see [Constants](#constants). |
| LINQ | Method syntax only (`orders.Where(...)`), never query syntax (`from o in ...`). |

```csharp
namespace Drainwave.PetriDish.Api.Orders;

internal sealed class OrderService(
    IOrderRepository orderRepository,
    IOrderMapper orderMapper,
    TimeProvider timeProvider) : IOrderService
{
    public async Task<Result<OrderDto>> GetOrderAsync(OrderIdValueObject orderId)
    {
        var order = await orderRepository.FindAsync(orderId);

        var result = order is null
            ? Result<OrderDto>.Failure(OrderErrors.NotFound(orderId))
            : Result<OrderDto>.Success(orderMapper.ToDto(order));

        return result;
    }

    public string DescribeStatus(OrderModel order)
    {
        var description = order.Status switch
        {
            OrderStatus.Placed => "Waiting to ship",
            OrderStatus.Shipped when order.ShippedAt < timeProvider.GetUtcNow().AddDays(-7) => "Shipped over a week ago",
            OrderStatus.Shipped => "Shipped",
            _ => "Unknown",
        };

        return description;
    }
}
```

## Naming

| Thing | Rule | Example |
|---|---|---|
| Interfaces | Prefix `I` | `IOrderRepository` |
| Constants | PascalCase | `MaxRetries`, not `MAX_RETRIES` |
| Async methods | Suffix `Async` | `GetOrderAsync` |
| API contracts | Suffix `Dto` | `OrderDto`, `CreateOrderDto` |
| Models | Suffix `Model`, for every plain class that holds domain state, including ones with an ID that live a long time (not for rules, deciders or services, which keep role names) | `OrderModel`, `StoryModel`, `OrderSummaryModel` |
| Records | Suffix `Record`, for a plain record that is neither a value object nor a DTO (a Dapper row, say) | `CustomerRecord` |
| Events and commands | Suffix `Event` or `Command` when that says more than `Record`; they are records, but the more descriptive suffix wins | `StoryQueuedEvent`, `StartBuildingCommand` |
| Services | Suffix `Service` on every service: backing services in the Api, domain services in Domain (repositories, mappers, rules and deciders keep their own role names) | `OrderService`, `IOrderService` |
| Controllers | Suffix `Controller` | `OrdersController` |
| Repositories | Suffix `Repository` | `OrderRepository`, `IOrderRepository` |
| Value objects | Suffix `ValueObject`; they are `sealed record`s, but the value object suffix wins over `Record` | `EmailAddressValueObject`, `OrderIdValueObject` |
| Abbreviations | **None**, except the universal ones: `Id`, `Url`, `Dto`, `Api`, `Http`, `Json`, `Sql` | `customer`, not `cust`; `quantity`, not `qty` |
| Tests | `Method_Scenario_Expected` | `GetOrderAsync_WhenOrderMissing_ReturnsNotFound` |

## Files and folders

- **One type per file, and the file is named after the type** (`EmailAddressValueObject.cs`). Break this only for a good reason, stated in a code comment or the PR. Accepted reasons: a nested private type, a generic and non-generic pair that belong together, or a tiny private helper used by one type.
- **Group by kind of type.** Put files in one folder per kind of C# type. Where a layer has business-area folders (`Domain/Delivery`, `Domain/Kernel`), each area holds its own kind folders (`Domain/Delivery/Models`). **Avoid mixing area folders and kind folders in the same folder.** Types that belong to no single area go in a `Kernel` area (the DDD shared kernel), so the layer root holds only areas. Keep `Kernel` to types more than one area uses. The kinds: `Models`, `Records`, `ValueObjects`, `Dtos`, `Interfaces`, `Enums`, `Extensions`, and so on for other kinds (`Services`, `Mappers`, `Controllers`, `Exceptions`).
- **Create a type folder only when something goes in it.** No empty folders, no placeholder files.
- **Namespaces follow the business-area folder and skip the type folder:** `Drainwave.PetriDish.Domain.Customers`, not `...Customers.ValueObjects`. Moving a type between kinds then never changes a namespace. Turn off IDE0130 in `.editorconfig` (`dotnet_diagnostic.IDE0130.severity = none`) so the analyzer doesn't ask for the folder in the namespace.
- **Applies to new and existing code.** Existing code is refactored to match (Christopher, 2026-11-14): renames, one type per file and type folders, in planned steps that keep each PR small.

```
Drainwave.PetriDish.Domain/
├── Customers/
│   ├── Enums/
│   │   └── CustomerStatus.cs
│   ├── Interfaces/
│   │   └── ICustomerRepository.cs
│   └── ValueObjects/
│       ├── CustomerIdValueObject.cs
│       └── EmailAddressValueObject.cs
└── Kernel/                  (types more than one area uses)
    └── Interfaces/
        └── IClock.cs
```

## Types for data

- **Money:** `decimal`, never `double` or `float`.
- **Dates with no time, times with no date:** `DateOnly` and `TimeOnly`.
- **Points in time:** `DateTimeOffset` (*Claude's pick*). It's what `TimeProvider.GetUtcNow()` returns, and it can't be mistaken for local time the way `DateTime` can.
- **IDs:** typed value objects (`OrderIdValueObject`, `CustomerIdValueObject`), so one can't be passed for another. New IDs use `Guid.CreateVersion7()`, which sorts by creation time and indexes well.
- **Domain concepts:** value objects, aggressively. See below.

## Value objects

**Make domain concepts value objects aggressively**, even when they have no rules yet: `EmailAddressValueObject`, `MoneyValueObject`, `QuantityValueObject`, `PhoneNumberValueObject`, `SkuValueObject`, and every ID. A primitive is fine only for something with no domain meaning (a loop counter, a log message).

| Topic | Rule |
|---|---|
| C# type | `sealed record`. A `record struct` can be created as `default` and skip validation, so it isn't used. |
| Where they're used | Everywhere **except DTOs**: Domain, Application and the Api's backing services all pass value objects. DTOs stay primitive; mappers convert. An enum is a `string` in a DTO and an `enum` in Domain; its value object does the translation. |
| Untrusted input | `static Result<T> Create(...)`: validates and returns every error. Use it for anything from a user, a request, a file or an outside API. |
| Trusted input | The public constructor, which **throws** `ArgumentException` on invalid values. Use it for values already known to be good: database rows, constants, tests. |
| Normalizing | Both paths normalize first: trim strings, lowercase emails, round money to 2 places. |
| `ToString()` | Returns the raw value (`"a@b.com"`), so logging and string interpolation read cleanly. |
| Conversion | **Implicit** conversion to the underlying primitive (`string email = emailAddress;`). Never implicit the other way; going in is always `Create` or the constructor. |
| Equality | Records give value equality for free. A value object holding a collection overrides `Equals` and `GetHashCode`, because records compare collections by reference. |
| Behavior | Operations belong on the value object (`money.Add(other)`, `range.Contains(date)`), and return new instances; value objects never change. |

```csharp
namespace Drainwave.PetriDish.Domain.Customers;

public sealed record EmailAddressValueObject
{
    public EmailAddressValueObject(string value)
    {
        var normalized = Normalize(value);
        if (!IsValid(normalized))
            throw new ArgumentException($"'{value}' is not a valid email address.", nameof(value));

        Value = normalized;
    }

    public string Value { get; }

    public static Result<EmailAddressValueObject> Create(string? value)
    {
        var normalized = Normalize(value);
        var result = IsValid(normalized)
            ? Result<EmailAddressValueObject>.Success(new EmailAddressValueObject(normalized))
            : Result<EmailAddressValueObject>.Failure(CustomerErrors.InvalidEmail);

        return result;
    }

    public override string ToString() => Value;

    public static implicit operator string(EmailAddressValueObject emailAddress) => emailAddress.Value;

    private static string Normalize(string? value) => (value ?? string.Empty).Trim().ToLowerInvariant();

    private static bool IsValid(string value) => value.Length <= 254 && MailAddress.TryCreate(value, out _);
}
```

```csharp
namespace Drainwave.PetriDish.Domain.Orders;

public sealed record OrderIdValueObject(Guid Value)
{

    public static OrderIdValueObject New() => new OrderIdValueObject(Guid.CreateVersion7());

    public override string ToString() => Value.ToString();

    public static implicit operator Guid(OrderIdValueObject orderId) => orderId.Value;
}
```

## Errors

- **Expected failures return a `Result` / `Result<T>`.** Not found, validation failed, conflict, not allowed: the caller must handle these, so they aren't exceptions.
- **Exceptions are for bugs and broken environments** (an impossible null, a dead database). Don't catch them in Domain or Application code; let them reach the boundary (API middleware, the CLI's top level), which logs them once and turns them into an error response.
- The `Result` type is **built in-house** and carries **a list of errors**, so validation can report every problem at once. Until a shared `Drainwave.*` library exists, it lives in the project's Domain layer. Default shape:

```csharp
namespace Drainwave.PetriDish.Domain;

public enum ErrorType
{
    Validation,
    NotFound,
    Conflict,
    Forbidden,
    Failure,
}

public sealed record Error(string Code, string Message, ErrorType Type);
```

```csharp
namespace Drainwave.PetriDish.Domain;

public sealed class Result<T>
{
    private Result(T? value, IReadOnlyList<Error> errors)
    {
        Value = value;
        Errors = errors;
    }

    public T? Value { get; }

    public IReadOnlyList<Error> Errors { get; }

    public bool IsSuccess => Errors.Count == 0;

    public bool IsFailure => !IsSuccess;

    public static Result<T> Success(T value) => new Result<T>(value, Array.Empty<Error>());

    public static Result<T> Failure(params Error[] errors) => new Result<T>(default, errors);
}
```

`ErrorType` exists so the API can pick an HTTP status without string-matching codes (see [Controllers](#controllers)). Codes are `Area.Problem` strings, e.g. `Order.NotFound`.

## Async

- Every method returning `Task`, `Task<T>`, `ValueTask` or `ValueTask<T>` ends in `Async`.
- **Never** block on async code: no `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()`. Make the caller async instead.
- **`CancellationToken` only where cancellation matters:** I/O, network calls, database queries, long-running work. It goes last, named `cancellationToken`, and is passed down to every call that accepts one.
- **Never use `ConfigureAwait(false)`**, libraries included.

## Architecture

The shape and the reasons are in [architecture.md](../architecture.md) and the .NET layout in [dotnet/architecture.md](architecture.md); this section is how it looks in C#. Apps use exactly these projects, in `src/Edge/` and `src/Core/` (and matching solution folders). Dependencies point inward, at Domain:

| Folder | Project | Holds | May reference |
|---|---|---|---|
| Edge | `Drainwave.<Product>.Contract` | Route constants, one interface per controller (`IOrdersApi`), DTOs | nothing |
| Edge | `Drainwave.<Product>.Api` (or `.Cli`, `.Worker`, `.Web`) | Controllers, one backing service per controller, mappers, `ToProblem`, middleware, `Program.cs` | Contract, Domain, Application (registration only) |
| Edge | `Drainwave.<Product>.Proxy` | NuGet package that calls the Api: a typed `HttpClient` implementing the Contract interfaces, plus its `Add<Product>Proxy()` | Contract only |
| Core | `Drainwave.<Product>.Domain` | Models, value objects, rules, domain services (all orchestration), the interfaces Domain needs (repositories, senders), `Result` and errors | nothing |
| Core | `Drainwave.<Product>.Application` | Implementations of Domain's interfaces: Dapper repositories, files, HTTP clients for outside systems. Public surface: only `AddApplication()` | Domain |

- **No Infrastructure project.** Persistence is one of the things Application implements for Domain.
- **Implementations in Application don't call each other.** Each depends only on Domain. Split them into one project per provider (`Drainwave.<Product>.Application.GitHub`) when there's more than one provider or provider independence matters; each exposes only its own `Add...()`.
- **One Domain project;** business areas are folders and namespaces inside it (`Drainwave.TheConn.Domain.Delivery`).
- **The Api knows Application by its registration extension only.** Everything else in Application is `internal`.
- **The request path:** controller → backing service (maps the DTO through an injected mapper, calls Domain) → Domain service or a Domain port → back out through the mapper. Anything that coordinates more than one call belongs in a Domain service, not the backing service.
- **The controller mirrors its Contract interface** (same route constants, same DTOs), and the Proxy implements it. The controller doesn't declare the interface because its actions return `ActionResult<T>` for ProblemDetails, which Contract can't reference; an architecture test fails if the two drift. *Claude's pick.*
- **Outside systems:** wrap one in its own API and call it through its Proxy package, or give it its own Contract project and implement the Domain port against it in Application. Its types never leave that adapter.
- **Versioning:** SemVer, one version for the whole solution; one build produces every package. A breaking change bumps the major version. Older API versions stay served and published side by side: versioned Contract namespaces and routes (`Drainwave.<Product>.Contract.V1`, `api/v1/orders`). *Claude's pick for the layout.*
- **Proxy failures:** a non-success response throws `<Product>ApiException` carrying the ProblemDetails, since Contract interfaces return DTOs. *Claude's pick; see Open items.*

Libraries and small tools use as few projects as the code needs, keeping the same direction.

### Architecture tests

`Drainwave.<Product>.Architecture.Tests` (MSTest, reflection only, no NetArchTest or similar) checks the rules in [architecture.md](architecture.md#architecture-tests) against the built assemblies, plus the C# specifics: Application's only public types are static classes of `Add...` extensions; every Contract interface method has a controller action with the same route and DTOs.

```csharp
[TestMethod]
public void Domain_ReferencesNoOtherAssembly()
{
    // Arrange
    var allowed = new[] { "System", "Microsoft" };

    // Act
    var references = typeof(OrderModel).Assembly.GetReferencedAssemblies()
        .Select(reference => reference.Name ?? string.Empty)
        .Where(name => !allowed.Any(prefix => name == prefix || name.StartsWith(prefix + ".")))
        .ToList();

    // Assert
    Assert.AreEqual(0, references.Count, string.Join(", ", references));
}
```

## Constants

**No magic strings and no magic numbers.** A literal that means something (a route, header name, config key, error code, claim type, limit, timeout, retry count, size) is a named `const`, never written inline. Obvious values (`0`, `1`, `-1`, `string.Empty`) and literals inside tests' own arrange data are fine.

- **Constants live in static classes, grouped by static classes.** The outer class is the project's constants holder; each group is a nested `static class` named for what it groups.
- **Minimal visibility.** Use the narrowest scope that works: a `private const` in the one class that uses it; otherwise `internal` in a constants class in that project; `public` only when another project needs it (Contract's route constants are the usual case).
- Group classes stay nested in their parent's file (the one-type-per-file rule doesn't apply to nested groups). Past about 200 lines, split by area into `<Area>Constants`.
- Prefer a stronger type where one fits: an `enum`, or a value object, over a string or number constant.

```csharp
namespace Drainwave.PetriDish.Application;

internal static class ApplicationConstants
{
    internal static class Retry
    {
        internal const int MaxAttempts = 3;
        internal const int DelaySeconds = 2;
    }

    internal static class Headers
    {
        internal const string CorrelationId = "X-Correlation-Id";
    }
}
```

## Dependency injection and configuration

- **Built-in Microsoft DI only**: no Autofac, no Scrutor, no assembly scanning.
- Each layer registers its own services in an `Add<Layer>()` extension method, called from the entry point.
- **Options pattern** for settings: bind a `sealed` options class per section and inject `IOptionsMonitor<T>`, so changed settings apply without a restart.
- **`IConfiguration` is read only in the composition root** (`Program.cs` and the `Add...` methods it calls). Everything else gets typed options.
- **Avoid singletons.** Register services **scoped**: it's the best tradeoff and the default. Transient only for something cheap and stateless that must not be shared. The one exception is app configuration (options and the objects that only wrap them), which may be a singleton. Never write a hand-rolled `static` or `Instance` singleton.
- **Inject by interface, always.** A class takes the interfaces it needs (`IOrderRepository`), never a concrete service. BCL abstractions (`TimeProvider`, `ILogger<T>`, `IOptionsMonitor<T>`) are fine as they are.
- **Never inject `IServiceCollection`.** It exists only in the composition root, where services are registered. *Claude's pick:* the same goes for `IServiceProvider`; no service locator, so dependencies stay visible in the constructor.

```csharp
namespace Drainwave.PetriDish.Application;

public static class DependencyInjection
{
    public static IServiceCollection AddApplication(this IServiceCollection services, IConfiguration configuration)
    {
        services.Configure<DatabaseOptions>(configuration.GetSection(DatabaseOptions.SectionName));
        services.AddScoped<IOrderRepository, OrderRepository>();
        return services;
    }
}
```

## Data access

- **Dapper** with hand-written SQL in Application repositories (implementing Domain's repository interfaces). SQL is parameterized, always; never build SQL by concatenating values.
- Repositories return domain models; mapping to DTOs happens in the Api.
- **Value objects are mapped by hand in the repository**, not with Dapper type handlers. Dapper reads each row into a `private sealed record` of primitives, and the repository builds the entity using the value objects' trusted constructors (data from the database is trusted). Writes pass `.Value` (or the implicit conversion) as parameters.
- Libraries don't do data access.

```csharp
namespace Drainwave.PetriDish.Application.Customers;

internal sealed class CustomerRepository(IDbConnectionFactory connectionFactory) : ICustomerRepository
{
    private const string FindSql = "SELECT Id, Email, Name FROM Customers WHERE Id = @Id";

    public async Task<CustomerModel?> FindAsync(CustomerIdValueObject customerId, CancellationToken cancellationToken)
    {
        using var connection = connectionFactory.Create();
        var command = new CommandDefinition(FindSql, new { Id = (Guid)customerId }, cancellationToken: cancellationToken);
        var row = await connection.QuerySingleOrDefaultAsync<CustomerRecord>(command);

        return row is null ? null : ToCustomer(row);
    }

    private static CustomerModel ToCustomer(CustomerRecord row) =>
        new CustomerModel(new CustomerIdValueObject(row.Id), new EmailAddressValueObject(row.Email), new CustomerNameValueObject(row.Name));

    private sealed record CustomerRecord(Guid Id, string Email, string Name);
}
```

## Mapping

- **Mapper classes injected through DI**, hand-written (no AutoMapper, Mapster, etc.), living in the Api and used by the backing services. One interface and class per pair of types: `IOrderMapper` / `OrderMapper`. Mappers are plain field assignments; value objects do the converting and validating, so mappers stay simple.
- Mappers are where DTO primitives become value objects and back. **Incoming** data goes through `Create`, so a mapper from a request DTO returns a `Result` with every invalid field. **Outgoing** data uses the implicit conversion or `.Value`.

## Validation

Two layers, each with its own job:

1. **Shape** on request DTOs with DataAnnotations (`[Required]`, `[Range]`, `[StringLength]`). `[ApiController]` turns these into a 400 automatically.
2. **Business rules** in Domain, by hand, returning a `Result` with **every** failure, not just the first.

## Controllers

- `[ApiController]` and attribute routing (`[Route("api/orders")]`).
- Actions return `ActionResult<T>`.
- **Thin:** each action calls its backing service (in the Api) and translates the result. No business logic, no data access, no mapping.
- Failures go out as **ProblemDetails** (RFC 9457), with the HTTP status chosen from the first error's `ErrorType` and all errors listed.

| `ErrorType` | HTTP status |
|---|---|
| `Validation` | 400 Bad Request |
| `Forbidden` | 403 Forbidden |
| `NotFound` | 404 Not Found |
| `Conflict` | 409 Conflict |
| `Failure` | 500 Internal Server Error |

```csharp
namespace Drainwave.PetriDish.Api.Orders;

[ApiController]
[Route("api/orders")]
public sealed class OrdersController(IOrderService orderService) : ControllerBase
{
    [HttpGet("{orderId:guid}")]
    public async Task<ActionResult<OrderDto>> GetAsync(Guid orderId)
    {
        var result = await orderService.GetOrderAsync(new OrderIdValueObject(orderId));
        return result.IsSuccess ? Ok(result.Value) : this.ToProblem(result.Errors);
    }
}
```

(`this.ToProblem(...)` is a shared extension in the Api project that applies the table above. With one `return` and a ternary, the action still follows the single-return rule.)

## Time

- **Production code never reads the real clock directly**: no `DateTime.Now`, `DateTime.UtcNow` or `DateTimeOffset.UtcNow`. Inject `TimeProvider` (built into .NET) and call `GetUtcNow()`. Register `TimeProvider.System` in the composition root.
- **Tests never use real time.** Pass any fake or mock of `TimeProvider`: Moq, `FakeTimeProvider`, or a hand-written one.

## Logging

- Inject `ILogger<T>`; no static loggers.
- **Never log secrets or personal data**: passwords, tokens, keys, names, emails, addresses, account numbers.
- **Exceptions are logged once, at the boundary**, by the middleware that catches them. Inner code doesn't log and rethrow.

## Testing

| Topic | Rule |
|---|---|
| Framework | MSTest |
| Mocks | Moq |
| Building the class under test | **Moq.AutoMock** (`AutoMocker`): `CreateInstance<T>()` makes the class under test with mocks for its dependencies, `.Use(...)` registers a real instance or a configured mock, `GetMock<T>()` reaches a mock (2026-11-11) |
| Assertions | MSTest's built-in `Assert` |
| Projects | One test project per `src` project: `Drainwave.<Product>.<Layer>.Tests` |
| What must be tested | All behavior in Domain, Application and the Api's backing services and mappers, with unit tests; the architecture tests in every app. |
| Unit and integration tests | **Written by the implementer** in the same PR as the code. |
| Integration tests | Use the **real implementations** of the classes working together, with **mocks only at the system's boundaries** (database, network, clock, file system). Not a test against a live database. |
| System (end-to-end) tests | **Owned by the tester**, planned during refinement and run in the testing phase; see [agent-workflow.md](../agent-workflow.md#5-testing-tester). |
| Per test | One behavior. Several asserts are fine if they check that same behavior. |
| Independence | **No temporal dependencies** ([principles.md](../principles.md), 13). Each test has its own temp folder, build output and state; wait on a signal or a fake clock, never `Task.Delay` or `Thread.Sleep`. `[DoNotParallelize]` isn't a fix for tests that clash. |
| Layout | `// Arrange`, `// Act`, `// Assert` comments, one per section that has code. **A section with nothing in it gets no comment** (no lone `// Arrange` above nothing); when act and assert are one line, use `// Act & Assert` |
| Names | `Method_Scenario_Expected` |
| Test data | **Builders** with fluent `With...` methods and sensible defaults, for models and anything with more than a couple of fields: `new CustomerBuilder().WithEmail("a@b.com").Build()`. Simple value objects are built directly with their constructor. Builders live in the test project. |

Because types are `internal` by default, every `src` project exposes its internals to its test project and to Moq, through `Directory.Build.props` (see [Repo layout](#repo-layout)).

```csharp
namespace Drainwave.PetriDish.Api.Tests.Orders;

[TestClass]
public sealed class OrderServiceTests
{
    [TestMethod]
    public async Task GetOrderAsync_WhenOrderMissing_ReturnsNotFound()
    {
        // Arrange
        var orderId = OrderIdValueObject.New();
        var orderRepository = new Mock<IOrderRepository>();
        orderRepository.Setup(r => r.FindAsync(orderId)).ReturnsAsync((OrderModel?)null);
        var service = new OrderService(orderRepository.Object, Mock.Of<IOrderMapper>(), Mock.Of<TimeProvider>());

        // Act
        var result = await service.GetOrderAsync(orderId);

        // Assert
        Assert.IsTrue(result.IsFailure);
        Assert.AreEqual(ErrorType.NotFound, result.Errors[0].Type);
    }
}
```

### Library facts the models get wrong

The local models were trained before these versions; their memory of the API is out of date (Christopher, 2026-11-08: #2 lost most of a day to it). **When the compiler disagrees with you, the compiler is right:** grep the package's real API in `~/.agent-team/api/<PackageId>/<version>.txt` (written by the dispatcher from the installed DLLs, 2026-11-08), check the package's DLL under `~/.nuget/packages/<id>/<version>/lib/` or write a two-line probe, never re-derive the API from memory. Add to this list whenever a fact costs a session.

| Package | Fact |
|---|---|
| MSTest 4 | `Assert.ThrowsException<T>` and `Assert.ThrowsExceptionAsync<T>` are **gone**: use `Assert.ThrowsExactly<T>` (exact type, returns the exception) or `Assert.Throws<T>` (that type or a subclass); async: `ThrowsExactlyAsync<T>` / `ThrowsAsync<T>`. |
| MSTest 4 | `StringAssert.DoesNotContain` doesn't exist: `Assert.IsFalse(text.Contains(part, StringComparison.Ordinal))`. |
| MSTest 4 | `Assert.IsInstanceOfType<T>(value)` exists (generic form). |
| Moq | `Mock.Get<T>(T mocked)` is generic: pass the mocked object typed as its interface (`Mock.Get((IFoo)obj)`); `Mock.Get(objectTyped) is Mock<IFoo>` is always false (CS0184). |
| Moq | `Mock<T>` is **not** `IDisposable`, and `mock.Object` never throws after anything is disposed. `Mock<T>.Object` hides `Mock.Object`, so `GetProperty("Object")` by reflection is ambiguous: cast to the non-generic `Mock` and read `.Object`. |
| Moq | A test project mocking its own `internal` fixtures needs `<InternalsVisibleTo Include="DynamicProxyGenAssembly2" />` in that test csproj (`Directory.Build.props` only covers `src` projects). |
| NuGet lock files | After adding, removing or changing a `PackageReference`, run `dotnet restore --force-evaluate` and **commit the changed `packages.lock.json`** with it. CI restores with `--locked-mode` and fails on a stale lock file before it compiles anything. |
| C# | A `for (var e = ex; …; e = e.InnerException)` loop types `e` as the exception's declared type; walk a chain as `Exception? e`. |
| C# | An explicit interface implementation (`void IDisposable.Dispose()`) is only callable through the interface: `((IDisposable)dish).Dispose()` or `using`. |

## Repo layout

```
petridish/
├── Directory.Build.props
├── Drainwave.PetriDish.slnx
├── src/
│   ├── Edge/
│   │   ├── Drainwave.PetriDish.Contract/
│   │   ├── Drainwave.PetriDish.Api/
│   │   └── Drainwave.PetriDish.Proxy/
│   └── Core/
│       ├── Drainwave.PetriDish.Domain/
│       └── Drainwave.PetriDish.Application/
└── tests/
    ├── Drainwave.PetriDish.Architecture.Tests/
    ├── Drainwave.PetriDish.Api.Tests/
    ├── Drainwave.PetriDish.Domain.Tests/
    └── Drainwave.PetriDish.Application.Tests/
```

- Production code in `src/`, tests in `tests/`.
- Shared settings live in one `Directory.Build.props` at the repo root, not repeated in each `.csproj`:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <WarningsAsErrors>$(WarningsAsErrors);nullable</WarningsAsErrors>
    <ImplicitUsings>enable</ImplicitUsings>
  </PropertyGroup>

  <!-- internal by default: let each project's tests, and Moq, see its internals -->
  <ItemGroup Condition="!$(MSBuildProjectName.EndsWith('.Tests'))">
    <InternalsVisibleTo Include="$(MSBuildProjectName).Tests" />
    <InternalsVisibleTo Include="DynamicProxyGenAssembly2" />
  </ItemGroup>
</Project>
```

## Comments and docs

- **XML doc comments (`///`) on public APIs only**: public types and public members. None on internal or private code.
- Write the summary as what the member does for the caller, not how it works.

## Left to the agent's judgment

Christopher has no preference on these; agents choose sensibly and stay consistent within a repo.

- Build enforcement: `.editorconfig` rules, analyzers, central package management, warnings-as-errors beyond nullable.
- How system tests reach real infrastructure (database in a container, SQLite, `WebApplicationFactory`): the tester's call per story.
- Expression-bodied members.
- Logging levels.

## Open items

- [ ] Enforce the suffixes, one-type-per-file and type folders with architecture tests.
- [ ] **Shared packages** `Drainwave.Results`, `Drainwave.Guards` and `Drainwave.ValueObjects` are designed, not built: [projects/value-object-packages.md](https://github.com/drainwave-dev/red-book/blob/main/projects/value-object-packages.md). Until they're published, `Result` and value objects live in each project's Domain layer as shown above; afterwards, value objects derive from `ValueObject<T>` and validate with `Ensure.That(...)`.
- [ ] Where the `ToProblem` extension and base test helpers live (another shared package, or per project).
- [ ] Proxy failures: throw `<Product>ApiException` (today's pick) or return a `Result`, which would mean Proxy and Contract taking a dependency on `Drainwave.Results`.
- [ ] TheConn's rebuild plan still uses an Infrastructure layer; align it when Christopher says (see [architecture.md](architecture.md#open-items)).
- [x] Test-context library: not built; Moq.AutoMock is used instead (Christopher, 2026-11-11).
- [ ] Which database the apps use (SQL Server, PostgreSQL, SQLite); Dapper works with all three.
