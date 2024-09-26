# Padrões de Métodos

## 1. DRY (Don't Repeat Yourself)

**Descrição:**  
O princípio DRY enfatiza a importância de evitar duplicação de código. Cada pedaço de conhecimento deve ter uma representação única e não redundante no sistema. A duplicação torna o código mais difícil de manter e propenso a erros.

**Exemplo de Código:**


#### Exemplo Errado:

```javascript
let price = 100;
let tax = price * 0.2;
let total = price + price * 0.2;
```

Aqui, o cálculo do imposto (`price * 0.2`) está sendo repetido duas vezes, o que pode causar inconsistência e dificuldade de manutenção caso o valor da taxa mude.

#### Exemplo Certo:

```javascript
let price = 100;
let taxRate = 0.2;
let tax = price * taxRate;
let total = price + tax;
```

Neste exemplo, criamos a variável `taxRate` para armazenar a taxa de imposto e reutilizamos essa variável no cálculo. Isso evita a repetição e torna o código mais claro e fácil de manter. Se a taxa mudar, você só precisa alterá-la em um lugar.

function calculateTotal(price) {
    const discount = calculateDiscount(price);
    return price - discount;
}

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
## 3. Evitar Código Morto
**Descrição**:  
Métodos não devem conter código que nunca é utilizado ou executado. O "código morto" polui a base de código, dificulta a manutenção e pode causar confusão. Remover código desnecessário ajuda a manter a clareza e eficiência do sistema.

**Exemplo de Código**:

**Errado**:
```javascript
function calculateTotal(price) {
    let tax = price * 0.1;
    let discount = 0; // Variável nunca utilizada
    return price + tax;
}
```

Neste exemplo, a variável `discount` é declarada mas nunca utilizada, representando código morto.

**Certo**:
```javascript
function calculateTotal(price) {
    let tax = price * 0.1;
    return price + tax;
}
```

No exemplo correto, a variável `discount` foi removida, resultando em um código mais limpo e fácil de entender.
