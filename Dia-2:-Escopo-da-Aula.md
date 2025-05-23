No segundo dia, aplicamos os conceitos aprendidos para construir um **Tutor IA** que ensina Clean Code, Design Patterns e Qualidade de Software. O projeto utiliza **Clean Architecture** de maneira simples e prática com **Spring Boot**.

**Objetivos:**

* Clean Architecture sem complexidade excessiva
* Alternar facilmente entre OpenAI e Anthropic
* Código claro e autoexplicativo
* Alta produtividade com Spring Boot

# Estrutura de Pacotes

```
src/main/java/com/tutor/ia/
│
├── adapter/
│   ├── controller/
│   │   └── TutorController.java
│   └── gateway/
│       ├── OpenAIGateway.java
│       └── AnthropicGateway.java
│
├── domain/
│   ├── entity/
│   │   ├── Question.java
│   │   └── Answer.java
│   ├── gateway/
│   │   └── LLMGateway.java
│   └── usecase/
│       └── AnswerQuestionUseCase.java
│
├── config/
│   ├── exception/
│   └── usecase/
│
└── util/
```

# Implementação Passo a Passo

## Domínio – Entidades e Regras

```java
public class Question {
    private String id;
    private String content;
    private String studentName;
    private LocalDateTime timestamp;

    public void validate() {
        if (content == null || content.trim().isEmpty()) {
            throw new DomainException("Pergunta não pode estar vazia");
        }
        if (content.length() > 1000) {
            throw new DomainException("Pergunta muito longa (máx: 1000 caracteres)");
        }
    }
}
```

## Caso de Uso – Orquestrando a Lógica

```java
public record AnswerQuestionUseCase(
    LLMGateway llmGateway,
    QuestionRepository repository
) {

    public Output execute(Input input) {
        var question = new Question();
        question.setContent(input.question());
        question.setStudentName(input.studentName());
        question.validate();

        String context = buildTutorContext();
        String answer = llmGateway.generateAnswer(question.getContent(), context);

        if (repository != null) {
            question.setAnswer(answer);
            repository.save(question);
        }

        return new Output(answer, question.getId());
    }
}
```

## Adaptadores – Interação com o Externo

```java
@RestController
@RequestMapping("/api/tutor")
public record TutorController(AnswerQuestionUseCase answerQuestion) {

    @PostMapping("/ask")
    public ResponseEntity<Response> askQuestion(@RequestBody @Valid Request request) {
        var input = new AnswerQuestionUseCase.Input(request.question(), request.studentName());
        var output = answerQuestion.execute(input);
        return ResponseEntity.ok(new Response(output.answer()));
    }
}
```

## Configuração Flexível – Troca Rápida de LLM

```yaml
llm:
  provider: ${LLM_PROVIDER:openai}

openai:
  api-key: ${OPENAI_API_KEY}
  model: gpt-4

anthropic:
  api-key: ${ANTHROPIC_API_KEY}
  model: claude-3
```

# Aplicação dos Princípios SOLID

**Inversão de Dependência:**

```java
public interface LLMGateway {
    String generateAnswer(String question, String context);
}

@Service
@ConditionalOnProperty(name = "llm.provider", havingValue = "openai")
public class OpenAIGateway implements LLMGateway {}
```

**Responsabilidade Única:**

* Controller: Receber e responder requisições
* UseCase: Orquestrar a lógica
* Gateway: Comunicação externa
* Entity: Validar regras de negócio

# Fluxo da Aplicação

```
POST /api/tutor/ask
 └─> TutorController
     └─> AnswerQuestionUseCase
         ├─> Question.validate()
         ├─> LLMGateway.generateAnswer()
         │   └─> OpenAI/Anthropic
         └─> QuestionRepository.save() [opcional]
```


# Como Executar

```bash
export LLM_PROVIDER=openai
export OPENAI_API_KEY=sua-chave

./gradlew bootRun

curl -X POST http://localhost:8080/api/tutor/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Explique DRY", "studentName": "Maria"}'
```

# Decisões Arquiteturais

* **Clean Architecture leve:** Só o necessário, sem excesso de abstrações.
* **Records:** Menos código, mais clareza e imutabilidade.
* **Spring Boot:** Produtividade com boas práticas.

# Possíveis Evoluções

* Perguntas por voz com Whisper API
* Contexto histórico de conversas
* Múltiplos tutores especializados

# Conclusão e Lições do Dia

> *"Simplicidade é a sofisticação suprema"* – Leonardo da Vinci

Neste dia vimos que:

* **Clean Architecture** é como desenhar claramente as fronteiras entre cômodos em uma casa.
* **SOLID** são os fundamentos que mantêm essa casa estável e organizada.
* **APIs e LLMs** são as ferramentas modernas que tornam nossa casa inteligente e versátil.
* **TDD** garante que cada mudança ou adição mantenha a casa segura e funcional.

Use esses conceitos na prática para criar sistemas robustos, flexíveis e fáceis de evoluir. 🚀
