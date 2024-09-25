# Injeção de Dependências

---

## 1. Redução de Acoplamento

**Descrição:**  
Em Clean Code, a redução de acoplamento é essencial para que as classes sejam independentes e facilmente reutilizáveis. A injeção de dependência é uma técnica que ajuda a atingir esse objetivo. Ao injetar dependências em vez de instanciá-las diretamente dentro das classes, o código fica mais modular e flexível. Isso permite a substituição de implementações concretas por interfaces ou mocks sem a necessidade de alterar o código principal.

**Exemplo de Código:**

**Errado:**
```csharp
public class UserService {
    private MySQLUserRepository userRepository = new MySQLUserRepository();
}
```

**Certo:**
```csharp
public class UserService {
    private IUserRepository userRepository;

    public UserService(IUserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

---

## 2. Controle de Ciclo de Vida

**Descrição:**  
Em Clean Code, o uso eficiente de recursos e a manutenção de estados previsíveis são fundamentais. A injeção de dependência permite que o ciclo de vida dos objetos seja controlado por um container de injeção. Isso melhora o gerenciamento de memória e garante que as dependências sejam criadas e destruídas de forma adequada, conforme necessário, sem responsabilidade direta da classe consumidora.

**Exemplo de Código:**

**Errado:**
```csharp
public class UserService {
    private UserRepository userRepository = new UserRepository();

    public void DoSomething() {
        // instâncias criadas repetidamente
        EmailService emailService = new EmailService();
    }
}
```

**Certo:**
```csharp
public class UserService {
    private readonly IUserRepository userRepository;
    private readonly IEmailService emailService;

    public UserService(IUserRepository userRepository, IEmailService emailService) {
        this.userRepository = userRepository;
        this.emailService = emailService;
    }
}
```

---

## 3. Facilita Testes Unitários (Testabilidade)

**Descrição:**  
Um dos pilares do Clean Code é a testabilidade do código. A injeção de dependência facilita a criação de testes unitários, pois permite que as dependências sejam facilmente substituídas por mocks ou stubs. Isso possibilita a criação de testes confiáveis e independentes, promovendo o TDD (Test Driven Development) e ajudando a garantir que cada unidade de código funcione corretamente em isolamento.

**Exemplo de Código:**

**Errado:**
```csharp
public class UserService {
    private UserRepository userRepository = new UserRepository();

    public void CreateUser(User user) {
        userRepository.Add(user);
    }
}
```

**Certo:**
```csharp
public class UserServiceTests {
    private Mock<IUserRepository> userRepositoryMock = new Mock<IUserRepository>();
    private UserService userService;

    public UserServiceTests() {
        userService = new UserService(userRepositoryMock.Object);
    }

    [Fact]
    public void CreateUser_ShouldCallAdd() {
        var user = new User();
        userService.CreateUser(user);
        userRepositoryMock.Verify(repo => repo.Add(user), Times.Once);
    }
}
```