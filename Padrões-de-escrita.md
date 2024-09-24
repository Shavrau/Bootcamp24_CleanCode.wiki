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