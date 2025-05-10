## Clean Code

### O que é?
Clean Code (Código Limpo) é código escrito de forma que qualquer desenvolvedor possa facilmente entender, modificar e manter.

### Analogia
Imagine sua casa: um código limpo é como uma casa bem organizada onde qualquer visitante encontra facilmente o que precisa, enquanto código "sujo" é como uma casa bagunçada onde nem você mesmo encontra as coisas.

### Exemplos de Clean Code:

**❌ Código Ruim:**
```java
public int calc(int x, int y) {
    // calcula área
    return x*y;
}
```

**✅ Código Limpo:**
```java
public int calcularAreaRetangulo(int largura, int altura) {
    return largura * altura;
}
```

### Princípios Essenciais
- **Nomes Descritivos:** Use nomes que expressem claramente o propósito
- **Funções Pequenas:** Cada função deve fazer apenas uma coisa
- **Sem Comentários Desnecessários:** O código deve ser auto-explicativo
- **Formatação Consistente:** Mantenha padrões de indentação e espaçamento

---

## SOLID

### O que é?
SOLID são cinco princípios que tornam o código mais flexível, fácil de manter e menos propenso a bugs.

### Analogia dos Princípios:

#### 1. **S**ingle Responsibility (Responsabilidade Única)
**Analogia:** Como um canivete suíço vs. ferramentas específicas. Uma classe deve ter apenas uma razão para mudar.
```java
// ❌ Faz muitas coisas
class User {
    void saveToDatabase() {...}
    void sendEmail() {...}
    void validateData() {...}
}

// ✅ Responsabilidade única
class User {...}
class UserRepository {
    void save(User user) {...}
}
class EmailService {
    void sendWelcomeEmail(User user) {...}
}
```

#### 2. **O**pen/Closed (Aberto/Fechado)
**Analogia:** Como adicionar plugins ao seu navegador. Aberto para extensão, fechado para modificação.
```java
// ✅ Extensível sem modificar código existente
interface PaymentProcessor {
    void processPayment(double amount);
}

class CreditCardProcessor implements PaymentProcessor {...}
class PayPalProcessor implements PaymentProcessor {...}
```

#### 3. **L**iskov Substitution (Substituição de Liskov)
**Analogia:** Como diferentes modelos de carros - todos devem poder acelerar e frear, independente do modelo.
```java
class Bird {
    void fly() {...}
}

// ❌ Pinguin não pode voar!
class Penguin extends Bird {
    @Override
    void fly() {
        throw new UnsupportedOperationException("Penguins can't fly!");
    }
}
```

#### 4. **I**nterface Segregation (Segregação de Interface)
**Analogia:** Como controles remotos específicos para cada aparelho, em vez de um controle universal confuso.
```java
// ❌ Interface "gorda"
interface WorkerInterface {
    void work();
    void eat();
    void sleep();
}

// ✅ Interfaces específicas
interface Workable {
    void work();
}
interface Feedable {
    void eat();
}
```

#### 5. **D**ependency Inversion (Inversão de Dependência)
**Analogia:** Como usar tomadas padronizadas - seus aparelhos dependem do padrão da tomada, não do tipo específico de energia.
```java
// ✅ Dependa de abstrações, não de implementações
class OrderService {
    private final PaymentProcessor paymentProcessor;
    
    public OrderService(PaymentProcessor paymentProcessor) {
        this.paymentProcessor = paymentProcessor;
    }
}
```

---

## Design Patterns (Padrões de Projeto)

### O que são?
Soluções reutilizáveis para problemas comuns no desenvolvimento de software.

### Analogia
Como receitas de cozinha: quando você tem um problema específico (ex: cortar cebola), existe uma "receita" testada (usar máscara para não chorar).

### Principais Padrões:

#### Criacionais
- **Singleton:** Como ter apenas um gerente na empresa

```mermaid
classDiagram
    class SingletonLazy {
        - SingletonLazy instance
        - SingletonLazy()
        + getInstance() SingletonLazy
    }

    note for SingletonLazy "Ensures a single instance, created on first request"
```

- **Factory Method:** Como uma fábrica que produz diferentes tipos de carros

#### Estruturais
- **Adapter:** Como um "Client" que espera trabalhar com uma interface conhecida, mas precisa adaptar algo diferente (extremamente comum em integrações entre APIs com convenções distintas, por exemplo).

```mermaid
classDiagram
    class Target {
        +request()
    }

    class Client {
        +doWork(Target target)
    }

    class Adaptee {
        +specialRequest()
    }

    class Adapter {
        +request()
    }

    Client --> Target
    Adapter ..|> Target
    Adapter --> Adaptee
```

- **Decorator:** Como adicionar extras ao seu pedido de pizza

#### Comportamentais
- **Strategy:** Como escolher diferentes rotas no GPS

```mermaid
classDiagram
    class ModelStrategy {
        +generateResponse(prompt)
    }

    class AIChatbot {
        - modelStrategy : ModelStrategy
        +generateResponse(prompt)
    }

    class ChatGPTStrategy {
        +generateResponse(prompt)
    }

    class ClaudeStrategy {
        +generateResponse(prompt)
    }

    class CopilotStrategy {
        +generateResponse(prompt)
    }

    AIChatbot --> ModelStrategy : uses
    ModelStrategy <|-- ChatGPTStrategy
    ModelStrategy <|-- ClaudeStrategy
    ModelStrategy <|-- CopilotStrategy
```

- **Observer:** Como notificações de celular quando algo acontece

### Exemplo Prático - Strategy Pattern

```java
// Interface para diferentes estratégias de pagamento
interface PaymentStrategy {
    void pay(double amount);
}

// Implementações específicas
class CreditCardPayment implements PaymentStrategy {
    public void pay(double amount) {
        System.out.println("Pagando R$" + amount + " com cartão de crédito");
    }
}

class PixPayment implements PaymentStrategy {
    public void pay(double amount) {
        System.out.println("Pagando R$" + amount + " com PIX");
    }
}

// Contexto que usa a estratégia
class PaymentProcessor {
    private PaymentStrategy strategy;
    
    public void setPaymentStrategy(PaymentStrategy strategy) {
        this.strategy = strategy;
    }
    
    public void processPayment(double amount) {
        strategy.pay(amount);
    }
}
```

---

## TDD (Test-Driven Development)

### O que é?
Metodologia onde você escreve os testes ANTES de escrever o código.

### Analogia
Como fazer um bolo: primeiro você define como o bolo deve ficar (cor, sabor, textura), depois segue a receita para alcançar esse resultado.

### Benefícios:
1. **Garante que o código funciona:** Se passou no teste, funciona!
2. **Documenta o comportamento:** Os testes servem como documentação
3. **Facilita refatoração:** Você pode mudar o código com segurança
4. **Design melhor:** Força você a pensar no uso antes da implementação

### Exemplo
```java
// Primeiro: escreva o teste
@Test
public void deveCalcularAreaRetangulo() {
    Calculator calc = new Calculator();
    assertEquals(20, calc.calcularAreaRetangulo(4, 5));
}

// Depois: implemente o código
public class Calculator {
    public int calcularAreaRetangulo(int largura, int altura) {
        return largura * altura;
    }
}
```

---

## Ciclo Red-Green-Refactor

### O que é?
O ciclo básico do TDD com três etapas bem definidas.

### Analogia
Como construir uma casa:
- **Red (Vermelho):** O arquiteto define como a casa deve ser
- **Green (Verde):** O construtor faz funcionar, mesmo que provisoriamente
- **Refactor (Refatorar):** O acabamento é feito para deixar tudo bonito e bem estruturado

### As Três Etapas

#### 1. 🔴 RED (Falha)
- Escreva um teste que falha
- O teste deve ser pequeno e específico
- Ele deve falhar porque a funcionalidade ainda não existe

```java
@Test
public void deveDividirDoisNumeros() {
    Calculator calc = new Calculator();
    assertEquals(2.0, calc.dividir(4, 2), 0.001);
    // Esse teste vai falhar porque dividir() não existe ainda
}
```

#### 2. 🟢 GREEN (Sucesso)
- Escreva o mínimo de código necessário para fazer o teste passar
- Não se preocupe com elegância, apenas faça funcionar
- "A gambiarra tem hora e lugar" - esse é o momento dela!

```java
public double dividir(int a, int b) {
    return 2.0; // Gambiarra: retorna sempre 2!
}
```

#### 3. 🔵 REFACTOR (Refatoração)
- Melhore o código mantendo os testes passando
- Elimine duplicação
- Torne o código mais legível e eficiente

```java
public double dividir(int dividendo, int divisor) {
    if (divisor == 0) {
        throw new IllegalArgumentException("Divisão por zero não é permitida");
    }
    return (double) dividendo / divisor;
}
```

### Por que funciona?
1. **Red** te força a definir o comportamento desejado
2. **Green** te dá foco na solução mínima
3. **Refactor** te permite melhorar sem medo

### Analogia Visual
```
🔴 → 🟢 → 🔵 → 🔴 → 🟢 → 🔵 → ...
Red  Green  Refactor  Red  Green  Refactor
```

É como andar de bicicleta: pedalar, equilibrar, ajustar direção, pedalar novamente...

---

## Resumo: Tudo Conectado

Estes conceitos funcionam juntos:

1. **Clean Code** define como escrever código legível
2. **SOLID** fornece princípios para estruturar bem o código
3. **Design Patterns** oferece soluções testadas para problemas comuns
4. **TDD** garante que o código funciona como esperado
5. **Red-Green-Refactor** é o processo para implementar com TDD

### Analogia Final
É como construir uma casa:
- **Clean Code:** Como organizar os cômodos
- **SOLID:** Os fundamentos e estrutura
- **Design Patterns:** Soluções arquitetônicas testadas
- **TDD:** O plano e as verificações de qualidade
- **Red-Green-Refactor:** O processo de construção em si

Próximo passo: praticar cada conceito com exemplos reais! 🚀