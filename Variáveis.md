# Padrões de Variáveis

## 1. Abreviações

**Descrição:**  
Evite o uso de abreviações não convencionais em nomes de variáveis. Abreviações podem causar confusão e dificultar a compreensão do código. Use nomes completos que descrevam claramente o propósito da variável.

**Exemplo de Código:**

**Errado:**
```javascript
const amt = 100;
```
**Certo:**
```javascript
const amount = 100;
```

---

## 2. Consistência

**Descrição:**  
Mantenha a consistência nos nomes das variáveis ao longo do código. Escolha uma convenção de nomenclatura (como camelCase ou snake_case) e mantenha-a em todas as partes do projeto. Isso ajuda a manter o código legível e compreensível.

**Exemplo de Código:**

**Errado:**
```javascript
const userName = 'Alice';
const user_age = 30;
```
**Certo:**
```javascript
const userName = 'Alice';
const userAge = 30;
```

---

## 3. Números Sem Significado

**Descrição:**  
Evite o uso de números mágicos (números que aparecem no código sem contexto). Use constantes com nomes descritivos para dar significado aos números e facilitar a manutenção.

**Exemplo de Código:**

**Errado:**
```javascript
const discount = price * 0.10; // 0.10 é um número mágico
```
**Certo:**
```javascript
const DISCOUNT_RATE = 0.10;
const discount = price * DISCOUNT_RATE;
```

---

## 4. Variáveis Não Utilizadas

**Descrição:**  
Evite declarar variáveis que não são usadas no código. Variáveis não utilizadas poluem o código e podem gerar confusão durante a leitura e manutenção. Sempre revise e remova variáveis desnecessárias.

**Exemplo de Código:**

**Errado:**
```javascript
const taxRate = 0.10;
const discount = 0.05;
const total = calculateTotal(items);
```

**Certo:**
```javascript
const total = calculateTotal(items);
```

---

## 5. Nomes Longos ou Verbosos

**Descrição:**  
Evite nomes de variáveis excessivamente longos ou verbosos. Embora nomes descritivos sejam importantes, nomes muito longos podem prejudicar a legibilidade. Encontre um equilíbrio entre clareza e concisão.

**Exemplo de Código:**

**Errado:**
```javascript
const totalAmountOfItemsInTheShoppingCart = 10;
```

**Certo:**
```javascript
const cartItemCount = 10;
```

---

## 6. Uso Adequado de Tipos de Variáveis

**Descrição:**  
Escolha o tipo de variável mais adequado ao contexto. Por exemplo, use `const` para variáveis cujo valor não mudará e `let` para variáveis cujo valor pode ser reatribuído. Isso torna as intenções claras para quem lê o código.

**Exemplo de Código:**

**Errado:**
```javascript
let taxRate = 0.10;
```

**Certo:**
```javascript
const taxRate = 0.10;
```

---

Esses tópicos ajudarão a enriquecer ainda mais a seção de **Padrões de Variáveis** no seu wiki!