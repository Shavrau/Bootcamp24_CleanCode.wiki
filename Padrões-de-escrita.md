# Padrões de Escrita

## 1. Comentários

**Descrição:**  
Comentários devem ser usados com moderação e apenas quando necessário. O código deve ser escrito de forma que seja claro e compreensível por si só. Comentários excessivos ou desatualizados podem causar confusão e dificultar a manutenção do código.

**Exemplo de Código:**

**Errado:**
```javascript
// Esta função adiciona dois números
function add(a, b) {
    return a + b; // retorna a soma
}
```
**Certo:**
```javascript
function add(a, b) {
    return a + b;
}
```

---

## 2. Constantes Sem Significado

**Descrição:**  
Constantes devem ter nomes descritivos que reflitam seu propósito. Usar nomes genéricos ou sem significado torna o código mais difícil de entender e pode levar a erros.

**Exemplo de Código:**

**Errado:**
```javascript
const X = 42;
```
**Certo:**
```javascript
const MAX_USERS = 42;
```

---

## 3. Nomes Significativos

**Descrição:**  
Os nomes de variáveis, funções e classes devem ser significativos e descritivos. Nomes claros ajudam a entender rapidamente a finalidade do código e melhoram a legibilidade.

**Exemplo de Código:**

**Errado:**
```javascript
function process(x) {
    // lógica aqui
}
```
**Certo:**
```javascript
function processOrder(order) {
    // lógica para processar o pedido
}
```

---

## 4. Código Morto

**Descrição:**  
Código morto, ou seja, código que não é mais utilizado, deve ser removido. Manter código desnecessário no projeto pode gerar confusão e dificultar a manutenção futura. A remoção do código morto simplifica a base de código e previne potenciais erros.

**Exemplo de Código:**

**Errado:**
```javascript
function calculateDiscount() {
    // função de desconto não usada
}

function applyDiscount(price) {
    return price * 0.9;
}
```

**Certo:**
```javascript
function applyDiscount(price) {
    return price * 0.9;
}
```

---

## 5. Formatação Consistente

**Descrição:**  
Manter uma formatação consistente em todo o projeto é fundamental para a legibilidade. Isso inclui o uso de indentação adequada, espaçamentos, quebras de linha e alinhamento de código. Ferramentas de formatação automática como Prettier podem ajudar a garantir a consistência.

**Exemplo de Código:**

**Errado:**
```javascript
function applyDiscount(price){return price*0.9;}
```

**Certo:**
```javascript
function applyDiscount(price) {
    return price * 0.9;
}
```

---

## 6. Linhas de Código Curta

**Descrição:**  
Linhas de código devem ser mantidas curtas. Linhas muito longas são difíceis de ler e podem ocultar lógica importante. Um bom limite é cerca de 80-100 caracteres por linha, de forma que o código caiba confortavelmente em uma tela sem rolagem horizontal.

**Exemplo de Código:**

**Errado:**
```javascript
function getFullName(firstName, middleName, lastName) { return `${firstName} ${middleName} ${lastName}`; }
```

**Certo:**
```javascript
function getFullName(firstName, middleName, lastName) {
    return `${firstName} ${middleName} ${lastName}`;
}
```