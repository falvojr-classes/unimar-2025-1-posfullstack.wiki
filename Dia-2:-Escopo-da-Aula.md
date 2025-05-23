## 📚 Sobre o Projeto

No segundo dia, aplicamos os conceitos aprendidos para construir um **Tutor IA** que ensina Clean Code, Design Patterns e Qualidade de Software. O projeto demonstra como aplicar Clean Architecture de forma **simples e produtiva** com Spring Boot.

### 🎯 Objetivos de Aprendizado

- **Simplicidade**: Clean Architecture sem overengineering
- **Flexibilidade**: Trocar entre OpenAI e Anthropic com uma configuração
- **Clareza**: Código que se explica sozinho
- **Produtividade**: Aproveitar o melhor do Spring Boot

## 📁 Estrutura de Pacotes Intuitiva

```
src/main/java/com/tutor/ia/
│
├── 🎮 adapter/              # Camada de Adaptadores
│   ├── controller/          # REST Controllers
│   │   └── TutorController.java
│   └── gateway/             # Implementações dos Gateways
│       ├── OpenAIGateway.java
│       └── AnthropicGateway.java
│
├── 🧠 domain/               # Núcleo do Domínio
│   ├── entity/              # Entidades e Modelos
│   │   ├── Question.java
│   │   └── Answer.java
│   ├── gateway/             # Interfaces (Contratos)
│   │   └── LLMGateway.java
│   └── usecase/             # Casos de Uso
│       └── AnswerQuestionUseCase.java
│
├── ⚙️ config/               # Configurações
│   ├── exception/           # Tratamento de Exceções
│   └── usecase/             # Beans dos Use Cases
│
└── 🛠️ util/                 # Utilitários
```

## 💻 Implementação Passo a Passo

### 1. Domínio - O Coração da Aplicação

**Entidade com Regras Claras:**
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

### 2. Caso de Uso - Orquestrando a Lógica

```java
public record AnswerQuestionUseCase(
    LLMGateway llmGateway,
    QuestionRepository repository  // Opcional
) {
    
    public Output execute(Input input) {
        // 1. Criar e validar
        var question = new Question();
        question.setContent(input.question());
        question.setStudentName(input.studentName());
        question.validate();
        
        // 2. Contexto especializado
        String context = buildTutorContext();
        
        // 3. Gerar resposta
        String answer = llmGateway.generateAnswer(
            question.getContent(), 
            context
        );
        
        // 4. Persistir (se configurado)
        if (repository != null) {
            question.setAnswer(answer);
            repository.save(question);
        }
        
        return new Output(answer, question.getId());
    }
}
```

### 3. Adaptadores - Conectando com o Mundo

**Controller Simples e Direto:**
```java
@RestController
@RequestMapping("/api/tutor")
public record TutorController(AnswerQuestionUseCase answerQuestion) {
    
    @PostMapping("/ask")
    public ResponseEntity<Response> askQuestion(@RequestBody @Valid Request request) {
        var input = new AnswerQuestionUseCase.Input(
            request.question(), 
            request.studentName()
        );
        
        var output = answerQuestion.execute(input);
        
        return ResponseEntity.ok(new Response(output.answer()));
    }
}
```

### 4. Configuração Flexível

**Troque o LLM com uma variável de ambiente:**
```yaml
llm:
  provider: ${LLM_PROVIDER:openai}  # ou 'anthropic'

openai:
  api-key: ${OPENAI_API_KEY}
  model: gpt-4

anthropic:
  api-key: ${ANTHROPIC_API_KEY}
  model: claude-3
```

## 🎯 Princípios SOLID Aplicados

### Inversão de Dependência
```java
// O domínio define a interface
public interface LLMGateway {
    String generateAnswer(String question, String context);
}

// A infraestrutura implementa
@Service
@ConditionalOnProperty(name = "llm.provider", havingValue = "openai")
public class OpenAIGateway implements LLMGateway { }
```

### Responsabilidade Única
- **Controller**: Receber e responder HTTP
- **UseCase**: Orquestrar a lógica
- **Gateway**: Comunicar com APIs externas
- **Entity**: Validar regras de negócio

## 🔄 Fluxo Completo

```
1. POST /api/tutor/ask
   └─> TutorController
       └─> AnswerQuestionUseCase
           ├─> Question.validate()
           ├─> LLMGateway.generateAnswer()
           │   └─> OpenAI/Anthropic API
           └─> QuestionRepository.save() [opcional]
```

## 🧪 Testes que Documentam

```java
@Test
void deveResponderPerguntaSobreCleanCode() {
    // Given
    var mockGateway = mock(LLMGateway.class);
    when(mockGateway.generateAnswer(any(), any()))
        .thenReturn("Clean Code é sobre escrever código que humanos entendem...");
    
    var useCase = new AnswerQuestionUseCase(mockGateway, null);
    
    // When
    var output = useCase.execute(
        new Input("O que é Clean Code?", "João")
    );
    
    // Then
    assertThat(output.answer()).contains("Clean Code");
}
```

## 🚀 Executando o Projeto

```bash
# Configure as variáveis
export LLM_PROVIDER=openai
export OPENAI_API_KEY=sua-chave

# Execute
./gradlew bootRun

# Teste
curl -X POST http://localhost:8080/api/tutor/ask \
  -H "Content-Type: application/json" \
  -d '{"question": "Explique o princípio DRY", "studentName": "Maria"}'
```

## 💡 Decisões Arquiteturais

### Por que Clean Architecture "Leve"?
- Apenas as camadas necessárias
- Sem abstrações desnecessárias
- Foco na clareza e manutenibilidade

### Por que Records?
- Imutabilidade garantida
- Menos código boilerplate
- Perfeito para DTOs e Use Cases

### Por que Spring Boot?
- Produtividade sem abrir mão dos princípios
- Ecossistema maduro
- Configuração por convenção

## 📈 Evoluções Possíveis

1. **Integração com Voz** - Whisper API para perguntas por áudio
2. **Histórico Contextual** - Manter conversas completas
3. **Múltiplos Tutores** - Especialistas em diferentes tópicos

## 🎓 Lições do Dia

> *"Simplicidade é a sofisticação suprema"* - Leonardo da Vinci

1. **Clean Architecture é sobre fronteiras, não camadas**
2. **Use abstrações onde fazem sentido**
3. **Aproveite o poder dos frameworks sem se acoplar**

---

**Próximo passo**: Aplicar estes conceitos em seus próprios projetos! 🚀