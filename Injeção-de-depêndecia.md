# Injeção de Dependências

## Acoplamento
A injeção de dependência reduz o acoplamento entre classes, o que significa que as classes não precisam instanciar suas dependências diretamente. Isso aumenta a modularidade e a flexibilidade do código. Quando uma classe depende de abstrações, como interfaces, em vez de implementações concretas, ela pode ser reutilizada e testada de maneira independente. O acoplamento reduzido facilita a manutenção e a evolução do sistema, permitindo que as implementações de dependências sejam alteradas sem afetar o restante do código.

**Exemplo:**

```csharp
# Antes da Injeção de Dependência
public class UserService {
    private MySQLUserRepository userRepository;

    public UserService() {
        this.userRepository = new MySQLUserRepository();
    }
}

# Após a Injeção de Dependência
public class UserService {
    private IUserRepository userRepository;

    public UserService(IUserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```
## Ciclo de Vida
O gerenciamento do ciclo de vida das dependências é uma parte crucial da injeção de dependência. Dependências podem ter diferentes ciclos de vida, como singleton, transient ou scoped, dependendo das necessidades da aplicação. Um container de injeção gerencia a criação e a destruição das instâncias, garantindo que os objetos sejam criados e reutilizados conforme necessário. Isso ajuda a controlar o uso de recursos e a garantir que as instâncias estejam sempre em um estado válido.

**Exemplo:**

```csharp
// Exemplo de configuração de ciclo de vida em um container de injeção
services.AddSingleton<IUserRepository, MySQLUserRepository>();
services.AddTransient<IEmailService, EmailService>();
services.AddScoped<IOrderService, OrderService>();
```

## Facilita Testes Unitários
A injeção de dependência facilita a criação de testes unitários, pois permite que as dependências reais sejam substituídas por mocks ou stubs. Isso promove o desenvolvimento orientado a testes (TDD) e ajuda a criar testes unitários confiáveis e independentes. Ao injetar dependências, os desenvolvedores podem simular diferentes comportamentos das classes dependentes, tornando os testes mais flexíveis e controláveis.

**Exemplo:**

```csharp
public class UserServiceTests
{
    private readonly Mock<IUserRepository> _userRepositoryMock;
    private readonly UserService _userService;

    public UserServiceTests()
    {
        _userRepositoryMock = new Mock<IUserRepository>();
        _userService = new UserService(_userRepositoryMock.Object);
    }

    [Fact]
    public void Test_CreateUser_ShouldCallRepository()
    {
        // Arrange
        var user = new User { Name = "Test User" };
        
        // Act
        _userService.CreateUser(user);

        // Assert
        _userRepositoryMock.Verify(repo => repo.Add(user), Times.Once);
    }
}

