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

## 4. Variáveis Localizadas

**Descrição:**  
Limite o escopo das variáveis ao mínimo necessário. Use variáveis locais sempre que possível em vez de variáveis globais. Isso evita conflitos de nomes e torna o código mais modular e fácil de entender.

**Exemplo de Código:**

**Errado:**
```javascript
let total;

function calculateTotal(price) {
    total = price + (price * 0.10);
}
```
**Certo:**
```javascript
function calculateTotal(price) {
    const taxRate = 0.10;
    const total = price + (price * taxRate);
    return total;
}
```