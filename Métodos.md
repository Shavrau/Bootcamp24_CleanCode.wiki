# Padrões de Métodos

## 1. DRY (Don't Repeat Yourself)

**Descrição:**  
O princípio DRY enfatiza a importância de evitar duplicação de código. Cada pedaço de conhecimento deve ter uma representação única e não redundante no sistema. A duplicação torna o código mais difícil de manter e propenso a erros.

**Exemplo de Código:**

#### Exemplo Errado:
```csharp
decimal price = 100;
decimal tax = price * 0.2m;
decimal total = price + price * 0.2m;
```
Aqui, o cálculo do imposto (`price * 0.2m`) está sendo repetido duas vezes, o que pode causar inconsistência e dificuldade de manutenção caso o valor da taxa mude.

#### Exemplo Certo:
```csharp
decimal price = 100;
decimal taxRate = 0.2m;
decimal tax = price * taxRate;
decimal total = price + tax;
```
Neste exemplo, criamos a variável `taxRate` para armazenar a taxa de imposto e reutilizamos essa variável no cálculo. Isso evita a repetição e torna o código mais claro e fácil de manter. Se a taxa mudar, você só precisa alterá-la em um lugar.

---

## 2. Efeitos Colaterais

**Descrição:**  
Métodos devem modificar apenas os dados que foram criados para modificar. Evitar efeitos colaterais inesperados em funções ajuda a manter o comportamento do sistema previsível e fácil de depurar.

**Exemplo de Código:**

**Errado:**
```csharp
int globalVariable = 10;

void IncrementGlobal() {
    globalVariable++;
}
```

**Certo:**
```csharp
int Increment(int value) {
    return value + 1;
}

int newValue = Increment(10);
```

---

## 3. Evitar Código Morto

**Descrição:**  
Métodos não devem conter código que nunca é utilizado ou executado. O "código morto" polui a base de código, dificulta a manutenção e pode causar confusão. Remover código desnecessário ajuda a manter a clareza e eficiência do sistema.

**Exemplo de Código:**

**Errado:**
```csharp
decimal CalculateTotal(decimal price) {
    decimal tax = price * 0.1m;
    decimal discount = 0; // Variável nunca utilizada
    return price + tax;
}
```
Neste exemplo, a variável `discount` é declarada mas nunca utilizada, representando código morto.

**Certo:**
```csharp
decimal CalculateTotal(decimal price) {
    decimal tax = price * 0.1m;
    return price + tax;
}
```
No exemplo correto, a variável `discount` foi removida, resultando em um código mais limpo e fácil de entender.