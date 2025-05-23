## Clean Code

**O que é?**
Clean Code (Código Limpo) é código fácil de entender, modificar e manter por qualquer desenvolvedor.

**Analogia:**
Como uma casa bem organizada: você encontra rapidamente tudo que precisa. Código "sujo" seria como uma casa desorganizada, onde você perde tempo procurando coisas simples.

**Exemplos:**

```java
// ❌ Errado
public int calc(int x, int y) {
    return x * y; // Sem clareza do objetivo
}

// ✅ Certo
public int calcularAreaRetangulo(int largura, int altura) {
    return largura * altura; // Nome claro e objetivo
}
```

**Princípios essenciais:**

* Nomes descritivos
* Funções pequenas (uma única tarefa)
* Código autoexplicativo (poucos comentários)
* Formatação consistente

---

## SOLID

SOLID são cinco princípios fundamentais que ajudam a criar código bem estruturado, flexível e fácil de manter.

### Single Responsibility (Responsabilidade Única)

**Uma classe deve ter apenas uma razão para mudar.**

```java
// ❌ Errado
class User {
    void saveToDatabase() {}
    void sendEmail() {}
    void validateData() {}
}

// ✅ Certo
class User {}
class UserRepository { void save(User user) {} }
class EmailService { void sendWelcomeEmail(User user) {} }
```

### Open/Closed (Aberto/Fechado)

**O código deve estar aberto para extensão, mas fechado para modificação.**

```java
// ✅ Certo
interface PaymentProcessor { void processPayment(double amount); }
class CreditCardProcessor implements PaymentProcessor {}
class PayPalProcessor implements PaymentProcessor {}
```

### Liskov Substitution (Substituição de Liskov)

**Classes derivadas devem ser substituíveis pelas suas classes base sem problemas.**

```java
// ❌ Errado: Quebra expectativa de uso
class Bird { void fly() {} }
class Penguin extends Bird {
    void fly() { throw new UnsupportedOperationException("Penguins can't fly!"); }
}

// ✅ Certo: Solução correta
class Bird {}
class FlyingBird extends Bird { void fly() {} }
class Penguin extends Bird {} // não implementa fly, pois não voa
```

### Interface Segregation (Segregação de Interface)

**Interfaces grandes devem ser divididas em interfaces menores e específicas.**

```java
// ❌ Errado
interface Worker { void work(); void eat(); }

// ✅ Certo
interface Workable { void work(); }
interface Feedable { void eat(); }
```

### Dependency Inversion (Inversão de Dependência)

**Dependa de abstrações, não de implementações concretas.**

```java
// ✅ Certo
class OrderService {
    private final PaymentProcessor processor;
    public OrderService(PaymentProcessor processor) {
        this.processor = processor;
    }
}
```

---

## Design Patterns

Design Patterns (Padrões de Projeto) são soluções testadas e comprovadas para resolver problemas comuns no desenvolvimento de software.

### Criacionais

* Singleton (feito em aula)
* Factory Method
* Abstract Factory

**Exemplo Singleton:**

```java
public class DatabaseConnection {
    private static DatabaseConnection instance;

    private DatabaseConnection() {}

    public static DatabaseConnection getInstance() {
        if (instance == null) {
            instance = new DatabaseConnection();
        }
        return instance;
    }
}
```

### Estruturais

* Adapter (feito em aula)
* Decorator
* Facade

**Exemplo Adapter:**

```java
// Interface padrão
interface Service { void execute(); }

// Adapter para CSV
public class AdapterCsv implements Service {
    public void execute() {
        System.out.println("Adaptando CSV...");
    }
}

// Adapter para XML
public class AdapterXml implements Service {
    public void execute() {
        System.out.println("Adaptando XML...");
    }
}

// Cliente usando adapters
public class Client {
    public void process(Service service) {
        service.execute();
    }
}
```

### Comportamentais

* Strategy (feito em aula)
* Observer
* Command

**Exemplo Strategy:**

```java
// Interface
interface ModelStrategy { String generateResponse(String prompt); }

// Implementações
class ChatGPTStrategy implements ModelStrategy {
    public String generateResponse(String prompt) {
        return "Resposta do ChatGPT para: " + prompt;
    }
}

class ClaudeStrategy implements ModelStrategy {
    public String generateResponse(String prompt) {
        return "Resposta do Claude para: " + prompt;
    }
}

// Contexto
class AIChatbot {
    private ModelStrategy strategy;

    public AIChatbot(ModelStrategy strategy) {
        this.strategy = strategy;
    }

    public void setStrategy(ModelStrategy strategy) {
        this.strategy = strategy;
    }

    public String chat(String prompt) {
        return strategy.generateResponse(prompt);
    }
}
```

---

## TDD (Test-Driven Development)

TDD é uma prática onde você escreve testes antes do código de produção, usando o ciclo Red-Green-Refactor:

* 🔴 **Red:** Primeiro você cria um teste que falha, definindo claramente o objetivo.
* 🟢 **Green:** Depois implementa a solução mínima para o teste passar rapidamente.
* 🔵 **Refactor:** Por último, melhora o código mantendo o teste válido.

**Analogia:**
Como construir uma casa:

* Red: define o projeto da casa (teste que falha).
* Green: constrói a estrutura básica rapidamente (código mínimo).
* Refactor: faz o acabamento e melhorias na estrutura (refatoração).

---

## Conclusão

Desenvolver software é como construir uma casa sólida e organizada:

* **Clean Code** é como manter sua casa arrumada, facilitando o uso diário.
* **SOLID** são os fundamentos estruturais, garantindo estabilidade e flexibilidade.
* **Design Patterns** são soluções arquitetônicas já testadas e aprovadas, como plantas e modelos pré-concebidos.
* **TDD** funciona como um controle rigoroso de qualidade, garantindo que tudo esteja conforme o planejado.

