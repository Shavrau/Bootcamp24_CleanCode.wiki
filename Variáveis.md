# Padrões de Variáveis

## 1. Abreviações

**Descrição:**  
Evite o uso de abreviações não convencionais em nomes de variáveis. Abreviações podem causar confusão e dificultar a compreensão do código. Use nomes completos que descrevam claramente o propósito da variável.

**Exemplo de Código:**

**Errado:**
```csharp
decimal amt = 100;
```

**Certo:**
```csharp
decimal amount = 100;
```

---

## 2. Consistência

**Descrição:**  
Mantenha a consistência nos nomes das variáveis ao longo do código. Escolha uma convenção de nomenclatura (como camelCase ou PascalCase) e mantenha-a em todas as partes do projeto. Isso ajuda a manter o código legível e compreensível.

**Exemplo de Código:**

**Errado:**
```csharp
string userName = "Alice";
int user_age = 30;
```

**Certo:**
```csharp
string userName = "Alice";
int userAge = 30;
```

---

## 3. Números Sem Significado

**Descrição:**  
Evite o uso de números mágicos (números que aparecem no código sem contexto). Use constantes com nomes descritivos para dar significado aos números e facilitar a manutenção.

**Exemplo de Código:**

**Errado:**
```csharp
decimal discount = price * 0.10m; // 0.10 é um número mágico
```

**Certo:**
```csharp
const decimal DISCOUNT_RATE = 0.10m;
decimal discount = price * DISCOUNT_RATE;
```

---

## 4. Variáveis Não Utilizadas

**Descrição:**  
Evite declarar variáveis que não são usadas no código. Variáveis não utilizadas poluem o código e podem gerar confusão durante a leitura e manutenção. Sempre revise e remova variáveis desnecessárias.

**Exemplo de Código:**

**Errado:**
```csharp
decimal taxRate = 0.10m;
decimal discount = 0.05m;
decimal total = CalculateTotal(items);
```

**Certo:**
```csharp
decimal total = CalculateTotal(items);
```

---

## 5. Nomes Longos ou Verbosos

**Descrição:**  
Evite nomes de variáveis excessivamente longos ou verbosos. Embora nomes descritivos sejam importantes, nomes muito longos podem prejudicar a legibilidade. Encontre um equilíbrio entre clareza e concisão.

**Exemplo de Código:**

**Errado:**
```csharp
int totalAmountOfItemsInTheShoppingCart = 10;
```

**Certo:**
```csharp
int cartItemCount = 10;
```

---

## 6. Uso Adequado de Tipos de Variáveis

**Descrição:**  
Escolha o tipo de variável mais adequado ao contexto. Por exemplo, use `const` para variáveis cujo valor não mudará e `var` ou `let` para variáveis cujo valor pode ser reatribuído. Isso torna as intenções claras para quem lê o código.

**Exemplo de Código:**

**Errado:**
```csharp
decimal taxRate = 0.10m;
```

**Certo:**
```csharp
const decimal taxRate = 0.10m;
```

---

Esses padrões ajudam a garantir que as variáveis em C# sejam nomeadas e utilizadas de forma clara e consistente, facilitando a manutenção e a legibilidade do código.