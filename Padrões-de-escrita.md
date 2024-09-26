Aqui está a seção de **Padrões de Escrita** com os exemplos em C#:

# Padrões de Escrita

## 1. Comentários

**Descrição:**  
Comentários devem ser usados com moderação e apenas quando necessário. O código deve ser escrito de forma que seja claro e compreensível por si só. Comentários excessivos ou desatualizados podem causar confusão e dificultar a manutenção do código.

**Exemplo de Código:**

**Errado:**
```csharp
// Esta função adiciona dois números
public int Add(int a, int b) {
    return a + b; // retorna a soma
}
```

**Certo:**
```csharp
public int Add(int a, int b) {
    return a + b;
}
```

---

## 2. Constantes Sem Significado

**Descrição:**  
Constantes devem ter nomes descritivos que reflitam seu propósito. Usar nomes genéricos ou sem significado torna o código mais difícil de entender e pode levar a erros.

**Exemplo de Código:**

**Errado:**
```csharp
const int X = 42;
```

**Certo:**
```csharp
const int MaxUsers = 42;
```

---

## 3. Nomes Significativos

**Descrição:**  
Os nomes de variáveis, funções e classes devem ser significativos e descritivos. Nomes claros ajudam a entender rapidamente a finalidade do código e melhoram a legibilidade.

**Exemplo de Código:**

**Errado:**
```csharp
public void Process(int x) {
    // lógica aqui
}
```

**Certo:**
```csharp
public void ProcessOrder(Order order) {
    // lógica para processar o pedido
}
```

---

## 4. Formatação Consistente

**Descrição:**  
Manter uma formatação consistente em todo o projeto é fundamental para a legibilidade. Isso inclui o uso de indentação adequada, espaçamentos, quebras de linha e alinhamento de código. Ferramentas de formatação automática, como o Visual Studio, podem ajudar a garantir a consistência.

**Exemplo de Código:**

**Errado:**
```csharp
public int ApplyDiscount(int price){return price*0.9;}
```

**Certo:**
```csharp
public int ApplyDiscount(int price) {
    return (int)(price * 0.9);
}
```

---

## 5. Linhas de Código Curtas

**Descrição:**  
Linhas de código devem ser mantidas curtas. Linhas muito longas são difíceis de ler e podem ocultar lógica importante. Um bom limite é cerca de 80-100 caracteres por linha, de forma que o código caiba confortavelmente em uma tela sem rolagem horizontal.

**Exemplo de Código:**

**Errado:**
```csharp
public string GetFullName(string firstName, string middleName, string lastName) { return $"{firstName} {middleName} {lastName}"; }
```

**Certo:**
```csharp
public string GetFullName(string firstName, string middleName, string lastName) {
    return $"{firstName} {middleName} {lastName}";
}
```

---

Esses padrões ajudam a garantir que o código em C# seja legível, consistente e fácil de manter.