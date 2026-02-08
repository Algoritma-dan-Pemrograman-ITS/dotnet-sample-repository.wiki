## 1. Prompting Standard for Test Generation

### Prompt Pattern
[ACTION] + [WHAT] + [SPECIFICATIONS] + [FORMAT]


### Good Prompts
Generate unit tests for Product entity:

- Test Create method (happy path + validations)

- Test UpdatePrice method

- Use AAA pattern

- FluentAssertions for assertions

Create CommandHandler tests for CreateProductCommandHandler:

- Mock IProductRepository and IUnitOfWork

- Test success scenario

- Test duplicate name error

- Verify repository interactions
Use NSubstitute.


### Bad Prompts
- make tests
- test product
- create unit test


---

## 2. Testing Workflow

### Phase 1: Analysis
- Analyze project structure
- Identify modules needing tests
- Check current test coverage

### Phase 2: Setup
- Create test project per module
- Setup base test classes
- Install testing dependencies

### Phase 3: Domain
- Test entities
- Test value objects
- Run and review tests

### Phase 4: Application
- Test CommandHandlers
- Test QueryHandlers
- Test validators

### Phase 5: Verification
- Run all tests
- Generate coverage report
- Identify coverage gaps

---

## 3. Testing Domain Layer

### What to Test
- Entities (Aggregate Roots)
- Value Objects
- Domain Events
- Business Rules

### Focus On
- Business rule validation
- State transitions
- Domain events
- Invariants
- Value object equality

### Skip
- Getters / setters
- Auto-properties
- Mapping logic

---

## 4. Example: Testing Entity (Product)


```csharp
public class Product : Entity
{
    public ProductName Name { get; private set; }
    public Money Price { get; private set; }
    public bool IsAvailable { get; private set; }

    public static Product Create(string name, decimal price)
    {
        if (string.IsNullOrWhiteSpace(name))
            throw new DomainException("Name cannot be empty");

        if (price <= 0)
            throw new DomainException("Price must be > 0");

        var product = new Product
        {
            Id = Guid.NewGuid(),
            Name = ProductName.Create(name),
            Price = Money.Create(price, "USD"),
            IsAvailable = true
        };

        product.AddDomainEvent(new ProductCreatedDomainEvent(product.Id));
        return product;
    }

    public void UpdatePrice(decimal newPrice)
    {
        if (newPrice <= 0)
            throw new DomainException("Price must be > 0");

        var oldPrice = Price.Amount;
        Price = Money.Create(newPrice, Price.Currency);

        AddDomainEvent(new ProductPriceChangedDomainEvent(
            Id, oldPrice, newPrice));
    }
}

Test
public class ProductTests
{
    [Fact]
    public void Create_WithValidData_ShouldCreateProduct()
    {
        var product = Product.Create("Pizza", 10m);

        product.Name.Value.Should().Be("Pizza");
        product.Price.Amount.Should().Be(10m);
        product.IsAvailable.Should().BeTrue();
    }

    [Theory]
    [InlineData(null)]
    [InlineData("")]
    [InlineData("   ")]
    public void Create_WithInvalidName_ShouldThrow(string name)
    {
        var act = () => Product.Create(name, 10m);

        act.Should().Throw<DomainException>();
    }

    [Theory]
    [InlineData(0)]
    [InlineData(-1)]
    public void Create_WithInvalidPrice_ShouldThrow(decimal price)
    {
        var act = () => Product.Create("Pizza", price);

        act.Should().Throw<DomainException>();
    }

    [Fact]
    public void Create_ShouldRaiseProductCreatedEvent()
    {
        var product = Product.Create("Pizza", 10m);

        product.DomainEvents.Should()
            .ContainSingle(e => e is ProductCreatedDomainEvent);
    }

    [Fact]
    public void UpdatePrice_ShouldUpdateAndRaiseEvent()
    {
        var product = Product.Create("Pizza", 10m);

        product.UpdatePrice(15m);

        product.Price.Amount.Should().Be(15m);
        product.DomainEvents
            .OfType<ProductPriceChangedDomainEvent>()
            .Should().ContainSingle();
    }
}
```

## 5. Testing Value Objects (Money)


```csharp
public class MoneyTests
{
    [Fact]
    public void Create_WithValidData_ShouldSucceed()
    {
        var money = Money.Create(10m, "usd");

        money.Amount.Should().Be(10m);
        money.Currency.Should().Be("USD");
    }

    [Theory]
    [InlineData(-1)]
    [InlineData(-10)]
    public void Create_WithNegativeAmount_ShouldThrow(decimal amount)
    {
        var act = () => Money.Create(amount, "USD");

        act.Should().Throw<DomainException>();
    }

    [Fact]
    public void Add_SameCurrency_ShouldReturnSum()
    {
        var a = Money.Create(10m, "USD");
        var b = Money.Create(5m, "USD");

        a.Add(b).Amount.Should().Be(15m);
    }

    [Fact]
    public void Equals_SameValue_ShouldBeEqual()
    {
        Money.Create(10m, "USD")
            .Should().Be(Money.Create(10m, "USD"));
    }
}

```


## 6. Testing Commands
### Mocking Rules

Mock:

- Repositories

- UnitOfWork

- External services

Do NOT mock:

- Entities

- Value Objects

```csharp
public class CreateProductCommandHandlerTests
{
    private readonly IProductRepository _repo;
    private readonly IUnitOfWork _uow;
    private readonly CreateProductCommandHandler _handler;

    public CreateProductCommandHandlerTests()
    {
        _repo = Substitute.For<IProductRepository>();
        _uow = Substitute.For<IUnitOfWork>();
        _handler = new CreateProductCommandHandler(_repo, _uow);
    }

    [Fact]
    public async Task Handle_WithValidCommand_ShouldSucceed()
    {
        _repo.GetByNameAsync(Arg.Any<string>(), Arg.Any<CancellationToken>())
            .Returns((Product)null);

        var result = await _handler.Handle(
            new CreateProductCommand("Pizza", 10m), default);

        result.IsSuccess.Should().BeTrue();
        await _repo.Received(1)
            .AddAsync(Arg.Any<Product>(), Arg.Any<CancellationToken>());
        await _uow.Received(1)
            .CommitAsync(Arg.Any<CancellationToken>());
    }

    [Fact]
    public async Task Handle_WithDuplicateName_ShouldFail()
    {
        _repo.GetByNameAsync(Arg.Any<string>(), Arg.Any<CancellationToken>())
            .Returns(Product.Create("Pizza", 10m));

        var result = await _handler.Handle(
            new CreateProductCommand("Pizza", 10m), default);

        result.IsSuccess.Should().BeFalse();
    }
}
```
## 7. Testing Queries

```csharp
public class GetProductByIdQueryHandlerTests
{
    [Fact]
    public async Task Handle_WhenFound_ShouldReturnDto()
    {
        var repo = Substitute.For<IProductReadRepository>();
        var handler = new GetProductByIdQueryHandler(repo);

        var id = Guid.NewGuid();
        repo.GetByIdAsync(id, Arg.Any<CancellationToken>())
            .Returns(new ProductDto { Id = id });

        var result = await handler.Handle(
            new GetProductByIdQuery(id), default);

        result.Should().NotBeNull();
        result.Id.Should().Be(id);
    }
}
```

## 8. Code Coverage

```csharp
dotnet test --collect:"XPlat Code Coverage"

dotnet tool install -g dotnet-reportgenerator-globaltool

reportgenerator \
  -reports:**/coverage.cobertura.xml \
  -targetdir:coverage-report \
  -reporttypes:Html
```

## 9. Best Practices
### Do
* One test = one behavior

* Use AAA pattern

* Fresh object per test

* Use Theory for variations

* Keep tests fast

### Don’t

* Shared state

* Magic numbers

* Database / HTTP calls

* Multiple behaviors in one test

## 10. Testing Stack

* xUnit

* FluentAssertions

* NSubstitute

* AutoFixture

* Coverlet