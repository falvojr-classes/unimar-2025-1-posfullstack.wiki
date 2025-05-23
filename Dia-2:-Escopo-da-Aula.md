No segundo dia, aplicamos os conceitos aprendidos para construir um **Tutor IA** que ensina Clean Code, Design Patterns e Qualidade de Software, usando **Clean Architecture** com **Spring Boot**.

**Objetivos:**

* Clean Architecture sem excesso de complexidade
* Alternar facilmente entre OpenAI (ChatGPT/Whisper) e Anthropic (Claude)
* Código claro e autoexplicativo
* Alta produtividade com Spring Boot

# Estrutura do Projeto (Clean Architecture)

A Clean Architecture organiza o projeto em camadas independentes, separando regras de negócio de detalhes técnicos e integrações externas:

```
src/main/java/com/tutor/ia/
│
├── adapter/                  # Camada de Adaptação – conecta o domínio ao mundo externo
│   ├── controller/           # Controllers REST (pontos de entrada HTTP)
│   │   └── TutorController.java
│   └── gateway/              # Gateways: integrações externas e APIs
│       ├── OpenAIGateway.java          # Integração com OpenAI (ChatGPT)
│       ├── AnthropicGateway.java       # Integração com Anthropic (Claude)
│       └── WhisperGateway.java         # Integração com OpenAI Whisper (Speech to Text)
│
├── domain/                   # Camada de Domínio – regras de negócio e lógica central
│   ├── entity/               # Entidades com validações de negócio
│   │   ├── Question.java
│   │   └── Answer.java
│   ├── gateway/              # Interfaces para integração (contratos que os gateways implementam)
│   │   ├── LLMGateway.java           # Contrato para LLMs
│   │   └── SpeechToTextGateway.java  # Contrato para Speech to Text
│   └── usecase/              # Casos de uso (aplicação da lógica de negócio)
│       ├── AnswerQuestionUseCase.java
│       └── AnswerVoiceQuestionUseCase.java
│
├── config/                   # Configurações e exceções
│   ├── exception/            # Tratamento de exceções de domínio
│   └── usecase/              # Beans e injeção de dependências dos casos de uso
│
└── util/                     # Utilitários auxiliares
```

**Resumo das Camadas:**

* **Domain:** O “coração” do sistema, onde ficam as regras de negócio puras, entidades, casos de uso e contratos (interfaces) para integração.
* **Adapters:** Fazem a ponte entre o domínio e o mundo externo (REST, APIs externas). Implementam as interfaces do domínio e traduzem requisições externas para chamadas ao núcleo do sistema.
* **Infrastructure:** (Pode estar diluída nos adapters) Foca em detalhes técnicos e configurações.

```mermaid
flowchart RL
 subgraph Entities["🏛️ Core"]
        Ent["📦 Entities"]
        IGat["🔗 Gateway Interfaces"]
  end
 subgraph Domain["💼 Domain"]
        UC["📋 Use Cases"]
        Entities
  end
 subgraph Adapters["⚙️ Adapters"]
        Con["🎮 Controllers"]
        Gat["🚪 Gateways"]
        Domain
  end
 subgraph Infrastructure["🏗️ Infrastructure"]
        Web["🌐 API REST"]
        Ext["🔌 External APIs (OpenAI/Anthropic)"]
        Adapters
  end
    Web --> Con
    Ext --> Gat
    Con --> UC
    Gat -. implements ..-> IGat
    UC --> Ent
    UC --> IGat

     Web:::infra
     Ext:::infra
     Con:::adapters
     Gat:::adapters
     UC:::domain
     Ent:::entities
     IGat:::entities

classDef infra fill:#e3f2fd,stroke:#1976d2,stroke-width:2px,color:#0d47a1
classDef adapters fill:#e8f5e8,stroke:#388e3c,stroke-width:2px,color:#1b5e20
classDef domain fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100
classDef entities fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f

class Web,Ext infra
class Con,Gat adapters
class UC domain
class Ent,IGat entities
```

# Implementação Passo a Passo

## Domínio – Entidades e Validações

No domínio, a entidade `Question` representa uma pergunta feita ao Tutor. Ela garante suas próprias regras de validação, independente de qualquer tecnologia.

```java
public class Question {
    private String id;
    private String content;
    private String studentName;
    private LocalDateTime timestamp;

    public void validate() {
        if (content == null || content.trim().isEmpty())
            throw new DomainException("Pergunta não pode estar vazia");
        if (content.length() > 1000)
            throw new DomainException("Pergunta muito longa (máx: 1000 caracteres)");
    }
}
```

## Caso de Uso – Perguntas por Texto

Orquestra a validação da pergunta, aciona o modelo de IA (ChatGPT/Claude) e registra a resposta.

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

## Caso de Uso – Perguntas por Voz

Outro caso de uso do domínio orquestra a transcrição do áudio usando Whisper (SpeechToTextGateway), e então reaproveita o fluxo de resposta textual.

```java
public record AnswerVoiceQuestionUseCase(
    SpeechToTextGateway speechToTextGateway,
    AnswerQuestionUseCase answerQuestionUseCase
) {

    public Output execute(AudioInput input) {
        String transcribedQuestion = speechToTextGateway.transcribe(input.audio());

        var textInput = new AnswerQuestionUseCase.Input(transcribedQuestion, input.studentName());

        return answerQuestionUseCase.execute(textInput);
    }
}
```

## Adaptadores – REST Controllers e Gateways

A camada de adaptação conecta tudo ao mundo externo: recebe requisições HTTP, chama casos de uso, ou integra com OpenAI/Anthropic/Whisper.

```java
@RestController
@RequestMapping("/api/tutor")
public record TutorController(
    AnswerQuestionUseCase answerQuestion,
    AnswerVoiceQuestionUseCase answerVoiceQuestion
) {

    @PostMapping("/ask")
    public ResponseEntity<Response> askQuestion(@RequestBody @Valid Request request) {
        var input = new AnswerQuestionUseCase.Input(request.question(), request.studentName());
        var output = answerQuestion.execute(input);
        return ResponseEntity.ok(new Response(output.answer()));
    }

    @PostMapping("/ask-voice")
    public ResponseEntity<Response> askVoiceQuestion(@RequestBody AudioRequest request) {
        var input = new AudioInput(request.audio(), request.studentName());
        var output = answerVoiceQuestion.execute(input);
        return ResponseEntity.ok(new Response(output.answer()));
    }
}
```

## Configuração Flexível

A escolha entre OpenAI (ChatGPT/Whisper) e Anthropic (Claude) é feita por configuração simples, facilitando a troca entre LLM providers:

```yaml
llm:
  provider: ${LLM_PROVIDER:openai}
```

# Fluxo da Aplicação

```
POST /api/tutor/ask
 └─> TutorController (adapter)
     └─> AnswerQuestionUseCase (use case - domain)
         ├─> Question.validate() (entity - domain)
         ├─> LLMGateway.generateAnswer() (interface/domain → adapter)
         └─> QuestionRepository.save() [opcional]

POST /api/tutor/ask-voice
 └─> TutorController (adapter)
     └─> AnswerVoiceQuestionUseCase (use case - domain)
         ├─> SpeechToTextGateway.transcribe() (interface/domain → WhisperGateway)
         └─> AnswerQuestionUseCase
```

# Como Executar o Projeto

```bash
export LLM_PROVIDER=openai
export OPENAI_API_KEY=sua-chave

./gradlew bootRun

curl -X POST http://localhost:8080/api/tutor/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Explique DRY", "studentName": "Maria"}'
```

# Conclusão

> *"Simplicidade é a sofisticação suprema"* – Leonardo da Vinci

**Praticamos conceitos de Clean Architecture na organização do sistema e, com o suporte do Spring Boot, aplicamos na prática princípios SOLID (como separação de responsabilidades, inversão de dependência e baixo acoplamento) e diversos Design Patterns (como Strategy, Adapter, Gateway, Controller e Service).**
Esses padrões e princípios não só tornam o código mais robusto, mas também facilitam a manutenção, a evolução e a integração com novas tecnologias.

Juntos, esses conceitos ajudam a criar sistemas realmente flexíveis e preparados para o futuro 🚀
