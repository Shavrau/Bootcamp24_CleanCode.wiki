# Padrões de Métodos

## 1. DRY (Don't Repeat Yourself)

**Descrição:**  
O princípio DRY enfatiza a importância de evitar duplicação de código. Cada pedaço de conhecimento deve ter uma representação única e não redundante no sistema. A duplicação torna o código mais difícil de manter e propenso a erros.

**Exemplo de Código:**

**Errado:**
```javascript
function calculateDiscount(price) {
    return price * 0.10;
}

function calculateTotal(price) {
    return price - calculateDiscount(price);
}
```
**Certo:**
```javascript
function calculateDiscount(price) {
    return price * 0.10;
}

function calculateTotal(price) {
    const discount = calculateDiscount(price);
    return price - discount;
}
```

---

## 2. Efeitos Colaterais

**Descrição:**  
Métodos devem modificar apenas os dados que foram criados para modificar. Evitar efeitos colaterais inesperados em funções ajuda a manter o comportamento do sistema previsível e fácil de depurar.

**Exemplo de Código:**

**Errado:**
```javascript
let globalVariable = 10;

function incrementGlobal() {
    globalVariable++;
}
```
**Certo:**
```javascript
function increment(value) {
    return value + 1;
}

const newValue = increment(10);
```

---

## 3. Nomes Claros

**Descrição:**  
Nomes de métodos devem ser descritivos e claros, permitindo que outros desenvolvedores compreendam rapidamente a funcionalidade sem precisar analisar a implementação.

**Exemplo de Código:**

**Errado:**
```javascript
function doStuff(data) {
    // lógica aqui
}
```
**Certo:**
```javascript
function fetchUserData(userId) {
    // lógica para buscar dados do usuário
}
```


---

## 4. SRP (Single Responsibility Principle)

**Descrição:**  
Cada método deve ter uma única responsabilidade e fazer apenas uma coisa. Isso facilita a manutenção e a reutilização do código.

**Exemplo de Código:**

**Errado:**
```javascript
function processOrder(order) {
    // lógica para processar o pedido
    sendConfirmationEmail(order);
}
```
**Certo:**
```javascript
function processOrder(order) {
    // lógica para processar o pedido
}

function sendConfirmationEmail(order) {
    // lógica para enviar e-mail de confirmação
}
```