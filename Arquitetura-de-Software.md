# Sumário

* Contexto e requisitos
* 1.1 Visão geral
* 1.2 Principais requisitos


* Arquitetura adotada
* 2.1 Padrão/arquitetura
* 2.2 Diagrama da arquitetura


* Fluxo de dados
* 3.1 Fluxo principal — Sessão de entrevista
* 3.2 Etapas, transformações e validações
* 3.3 Fluxo secundário — Cadastro de vaga por OCR
* 3.4 Pipeline de fala → texto → análise (on-device)


* Tecnologias e frameworks
* Comunicação entre componentes
* 5.1 View ↔ ViewModel
* 5.2 ViewModel → Serviços/Dados
* 5.3 Navegação (AppRouter)
* 5.4 Resumo


* Pontos em aberto

---

## 1. Contexto e requisitos

### 1.1 Visão geral

O sistema tem como objetivo simular entrevistas de emprego para candidatos das áreas de Desenvolvimento e Design, fornecendo análise automatizada da comunicação das respostas fornecidas pelo usuário. O projeto está fundamentado no seguinte Challenge Statement:

* **Big Idea:** Entrevista de emprego
* **Essential Question:** Como podemos ajudar quem está começando em dev/design a explicar seu raciocínio técnico com mais clareza durante uma entrevista de emprego?
* **Challenge:** Desenvolva uma ferramenta que simule entrevistas para quem está entrando em dev/design, analisando a comunicação da resposta e oferecendo feedback prático para melhorá-la.
* **Challenge Response (proposta de solução):** aplicativo que simula entrevistas de emprego em voz alta para candidatos ingressantes em tech/design, fornecendo feedback imediato sobre clareza, vícios de linguagem e pausas na resposta — sem realizar avaliação de correção técnica do conteúdo.

O escopo funcional do sistema deriva de achados obtidos na fase de pesquisa do processo (survey com n=50 e entrevistas qualitativas com um recrutador de RH, um avaliador técnico e candidatos das áreas-alvo), sintetizados a seguir:

* → 70% dos respondentes relatam ansiedade frequente durante entrevistas;
* → O problema de comunicação mais reportado é a dificuldade de estruturar e verbalizar o raciocínio técnico;
* → 66% dos respondentes nunca receberam retorno estruturado sobre sua comunicação em processos seletivos anteriores.

A solução está estruturada em torno da entidade central Vaga (JobPosting): o usuário cadastra uma vaga de interesse — via entrada de texto ou extração de imagem — e o sistema gera, a partir do conteúdo dessa vaga, um conjunto de perguntas e a respectiva análise de feedback. O processamento de linguagem natural e de reconhecimento de fala ocorre integralmente em ambiente local (on-device), por meio de frameworks nativos da plataforma Apple: Speech, Vision e Foundation Models.

### 1.2 Principais requisitos

Requisitos com impacto direto sobre as decisões de arquitetura descritas neste documento.

* **Requisito 1 (Funcional):** O sistema deve suportar simulação de entrevista por voz, com geração dinâmica de perguntas a partir da descrição da vaga cadastrada. *(Referência: RF01, RF22)*
* **Requisito 2 (Funcional):** O sistema deve gerar feedback sobre a comunicação da resposta — estrutura, vícios de linguagem e pausas, sem realizar necessariamente realizar a avaliação de correção técnica do conteúdo. *(Referência: RF07, RF08, RF09, RF11)*
* **Requisito 3 (Funcional):** O sistema deve permitir o cadastro e a persistência local de vagas, incluindo extração de texto a partir de imagem via reconhecimento óptico de caracteres. *(Referência: RF20, RF21, RF24, RF25)*
* **Requisito 4 (Não funcional):** Todo processamento de fala e de linguagem natural deve ocorrer localmente (on-device), sem transmissão de dados a servidores externos. *(Referência: RNF01, RNF04)*
* **Requisito 5 (Não funcional):** O sistema requer compatibilidade com iOS 26 ou superior e hardware elegível para execução do Apple Intelligence — restrição que define o piso técnico da solução. *(Referência: RNF02)*
* **Requisito 6 (Não funcional):** A latência de resposta deve ser suficientemente baixa para preservar a fluidez da sessão de simulação. *(Referência: RNF03)*
* **Requisito 7 (Não funcional):** A interface deve minimizar a carga cognitiva exigida do usuário, dado que o contexto de uso está associado a estados de ansiedade. *(Referência: RNF05)*

---

## 2. Arquitetura adotada

### 2.1 Padrão/arquitetura

A arquitetura adotada é MVVM (Model-View-ViewModel), complementada por um componente de navegação leve (AppRouter) e por uma camada de serviços responsável por isolar os frameworks nativos da plataforma.

O sistema é implementado em SwiftUI, cujo mecanismo de binding declarativo (`@Observable`) corresponde diretamente à separação View/ViewModel — não sendo necessária nenhuma camada de adaptação para que o padrão funcione. O MVVM permite dividir o trabalho por tela (uma pasta View + ViewModel por funcionalidade em `Features/`) sem exigir a curva de aprendizado ou o custo de configuração de padrões mais elaborados. A arquitetura adotada é complementada por dois elementos adicionais:

* **AppRouter** — centraliza o estado de navegação condicional (exemplo: primeira vez cadastrando vaga, ou retomando uma vaga salva).
* **Camada de serviços** — isola os ViewModels dos frameworks do sistema (Speech, Vision, Foundation Models, SwiftData, AVFoundation) por trás de protocolos, obtendo o principal benefício de isolamento de uma Clean Architecture sem o custo das camadas adicionais.

**Responsabilidades por camada:**

* **View**
* *Responsabilidade:* Renderizar UI e capturar interação; Observa o estado do View-Model
* *Não faz:* Regras de negócio e acesso a frameworks


* **ViewModel**
* *Responsabilidade:* Estado da tela, orquestração, validações, transformação de dados
* *Não faz:* Renderização e chamada direta a frameworks do sistema


* **Service**
* *Responsabilidade:* Encapsular um framework nativo atrás de um protocolo
* *Não faz:* Conhecer a UI ou o estado de tela


* **Model**
* *Responsabilidade:* Estruturas de dados (`@Model`, `@Generable`, DTOs)
* *Não faz:* Lógica de apresentação


* **AppRouter**
* *Responsabilidade:* Estado e decisões de navegação
* *Não faz:* Regras de negócio de tela



Essa organização se materializa na seguinte estrutura de pastas do repositório, onde `App/` corresponde ao AppRouter, `Services/` à camada de serviços (uma subpasta por framework isolado), e `Features/` a cada tela no padrão View + ViewModel:

```text
Voxy/                         (raiz do repositório)
├── Voxy.xcodeproj
│
├── Voxy/                     (código do app)
│   │
│   ├── App/
│   │   ├── InterviewPrepAppApp.swift     (@main)
│   │   └── AppRouter.swift               (navegação — AD1)
│   │
│   ├── Models/
│   │   ├── JobPosting.swift              (@Model do SwiftData)
│   │   ├── GeneratedInterview.swift      (@Generable — perguntas)
│   │   ├── AnswerFeedback.swift          (@Generable — feedback por resposta)
│   │   └── SessionSummary.swift          (@Generable — resumo final)
│   │
│   ├── Services/                         (camada de serviço — AD8)
│   │   │
│   │   ├── AudioCapture/
│   │   │   └── AudioRecorder.swift       (AVAudioEngine)
│   │   │
│   │   ├── SpeechTranscription/
│   │   │   └── SpeechTranscriptionService.swift
│   │   │
│   │   ├── QuestionGeneration/
│   │   │   ├── QuestionGenerator.swift          (protocolo)
│   │   │   ├── FoundationModelsQuestionGenerator.swift
│   │   │   └── FakeQuestionGenerator.swift      (Fase 1)
│   │   │
│   │   ├── FeedbackEngine/
│   │   │   ├── FeedbackEngine.swift             (protocolo)
│   │   │   ├── FoundationModelsFeedbackEngine.swift
│   │   │   └── FakeFeedbackEngine.swift         (Fase 1)
│   │   │
│   │   ├── OCR/
│   │   │   └── JobPostingTextExtractor.swift    (Vision framework, RF21)
│   │   │
│   │   └── JobPostingStore/
│   │       └── JobPostingStore.swift            (SwiftData, RF20/24/25)
│   │
│   ├── Features/                         (uma pasta por tela)
│   │   │
│   │   ├── JobPostingForm/               (cadastro de vaga)
│   │   ├── JobPostingList/               (lista de vagas)
│   │   ├── InterviewSession/             (gravação + navegação entre perguntas)
│   │   ├── AnswerFeedback/               (feedback por resposta)
│   │   └── SessionSummary/               (resumo final)
│   │       └── (cada pasta com View.swift + ViewModel.swift)
│   │
│   ├── DesignSystem/                     (componentes reutilizáveis de UI)
│   │
│   ├── Resources/
│   │   ├── Assets.xcassets
│   │   └── Localizable.xcstrings
│   │
│   └── Supporting Files/
│       └── Info.plist
│
├── InterviewPrepAppTests/
│   ├── FeedbackEngineTests.swift
│   ├── QuestionGeneratorTests.swift
│   └── JobPostingStoreTests.swift
│
├── docs/                                 (as documentações)
│   ├── requisitos_sistema.md
│   ├── historias_de_usuario.md
│   ├── arquitetura_e_tasks.md
│   ├── tasks_incrementais.md
│   └── analise_pesquisa_investigate.md
│
├── .gitignore
└── README.md

```

### 2.2 Diagrama da arquitetura

O diagrama mostra os principais componentes, quem se comunica com quem e onde os frameworks externos entram. As setas indicam a direção da dependência/chamada; os resultados retornam pelo caminho inverso (via `async/await` e atualização de estado observável).

*Imagem 2: Diagrama de arquitetura em camadas*

Versão ASCII (fallback):

```text
        ┌──────────┐
        │ Usuário  │
        └────┬─────┘
             │ interação
             ▼
   ┌───────────────────────┐      controla       ┌───────────┐
   │        Views          │◄────────────────────│ AppRouter │
   │      (SwiftUI)        │                      └───────────┘
   └───────────┬───────────┘
     binding ▲ │ ações (intents)
             │ ▼
   ┌───────────────────────┐
   │      ViewModels       │  (@Observable — estado da tela)
   └───────────┬───────────┘
      chama    │  (via protocolo)
               ▼
   ┌───────────────────────┐        ┌──────────────────────────┐
   │       Services        │───────►│  Frameworks do sistema   │
   │   (fachadas/protoc.)  │        │  SwiftData · Vision ·    │
   └───────────┬───────────┘        │  FoundationModels ·      │
               │ produz/consome     │  AVFoundation · Speech   │
               ▼                    └──────────────────────────┘
   ┌───────────────────────┐
   │        Models         │  (@Model, @Generable)
   └───────────────────────┘

```

Basicamente esse diagrama funciona pela regra de dependência: as setas apontam sempre "para baixo" (View → ViewModel → Service → Framework). Nenhuma camada inferior conhece a superior. Os Models são compartilhados como tipos de dados, sem lógica de UI.

---

## 3. Fluxo de dados

Fluxo escolhido por ser o mais significativo: Sessão de entrevista — do toque do usuário até a exibição das perguntas e do feedback. (Um segundo fluxo, o de cadastro de vaga por OCR, é resumido ao final.)

### 3.1 Fluxo principal — Sessão de entrevista

*Imagem 3: Fluxo de dados principal*

### 3.2 Etapas, transformações e validações

* **1. Seleção da vaga**
* *Entrada:* JobPosting persistido
* *Validação:* Valida se ‘jobDescription’ não está vazio
* *Saída:* Descrição limpa (trim)


* **2. Geração de perguntas**
* *Entrada:* Descrição da vaga
* *Validação:* Prompt + schema @Generable
* *Saída:* `[String]` (10 perguntas)


* **3. Gravação**
* *Entrada:* Áudio do microfone
* *Validação:* ‘AVAudioEngine’ captura buffers PCM (tap)
* *Saída:* Stream de áudio


* **4. Transcrição**
* *Entrada:* Buffers de áudio
* *Validação:* 'SpeechAnalyzer' + 'SpeechTranscriber' convertem fala→texto
* *Saída:* Texto da resposta


* **5. Feedback**
* *Entrada:* Pergunta + resposta
* *Validação:* Prompt + schema @Generable
* *Saída:* AnswerFeedback


* **6. Resumo**
* *Entrada:* Conjunto de feedbacks
* *Validação:* Agregação + prompt final
* *Saída:* SessionSummary


* **7. Persistência**
* *Entrada:* Estado da sessão
* *Validação:* JobPostingStore grava via SwiftData
* *Saída:* Dados persistidos



**Princípio geral**
Dados entram pela View → validados/normalizados no ViewModel → processados por um Service (que fala com o framework) → o resultado assíncrono retorna via `async/await`, atualiza uma propriedade `@Observable` do ViewModel → o SwiftUI re-renderiza automaticamente a View.

### 3.3 Fluxo secundário — Cadastro de vaga por OCR

`JobPostingFormView` → usuário escolhe uma imagem (PhotosPicker) → a View extrai `Data` do item → `JobPostingFormViewModel` chama `JobPostingTextExtractor` (Vision) → texto reconhecido preenche o campo de descrição → ao salvar, o ViewModel valida título/descrição e persiste via `JobPostingStore` (SwiftData).

### 3.4 Pipeline de fala → texto → análise (on-device)

`InterviewSessionView` → usuário usa o microfone para gravar resposta -> 'Transcriber' → áudio capturado é transmitido para o serviço do Speech (análise + transcrição) → transcrição final é transformada em uma string → `FoundationModels` → gera a análise da resposta do usuário a partir da transcrição → feedback é gerado e apresentado ao usuário

```text
Microfone
   │  AVAudioEngine.inputNode.installTap(...)
   ▼
Buffers PCM  ──(AVAudioConverter p/ bestAvailableAudioFormat)──►  AnalyzerInput
                                                                        │
                                                                        ▼
                                              SpeechAnalyzer + SpeechTranscriber
                                                                        │  transcriber.results (AsyncSequence)
                                                                        ▼
                                             AttributedString → String (texto final)
                                                                        │
                                                                        ▼
                              FoundationModels: session.respond(generating: AnswerFeedback)
                                                                        │
                                                                        ▼
                                                  feedback estruturado (@Generable) → UI

```

---

## 4. Tecnologias e frameworks

Priorizadas por impacto da arquitetura.

* **SwiftUI**
* *Papel no projeto:* Camada de View declarativa
* *Impacto arquitetural:* Define o "V" e viabiliza o binding View↔ViewModel sem adaptadores


* **Observation (@Observable)**
* *Papel no projeto:* Estado observável dos ViewModels
* *Impacto arquitetural:* Cola nativa do MVVM; a View re-renderiza ao mudar o estado


* **Foundation Models**
* *Papel no projeto:* Geração de perguntas e feedback on-device @Generable, LanguageModelSession
* *Impacto arquitetural:* Núcleo de IA; isolado atrás de QuestionGenerator/FeedbackEngine; exige gestão de sessão/tokens


* **SwiftData @Model**
* *Papel no projeto:* Persistência local de vagas
* *Impacto arquitetural:* Isolado por JobPostingStore; integra à View via @Query na lista


* **Vision**
* *Papel no projeto:* OCR do print da vaga
* *Impacto arquitetural:* Isolado por JobPostingTextExtractor


* **AVFoundation**
* *Papel no projeto:* Captura de áudio pelo AVAudio + AVSpeechSynthesizer para text-to-speech
* *Impacto arquitetural:* Isolado por AudioRecorder/AVSpeechSynthesizer


* **Speech**
* *Papel no projeto:* Transcrição fala → texto on-device (`SpeechAnalyzer` + `SpeechTranscriber`, iOS 26)
* *Impacto arquitetural:* Isolado por `SpeechTranscriptionService`/`SpeechAnalyzeManager`



---

## 5. Comunicação entre componentes

### 5.1 View ↔ ViewModel

A View mantém uma referência ao ViewModel (`@State`/`@Bindable`) marcado com `@Observable`.

* **View → ViewModel:** a View chama métodos (intents), ex.: `generateQuestions()`, ou escreve em propriedades via Binding (`$viewModel.title`).
* **ViewModel → View:** o ViewModel apenas altera suas propriedades observáveis; o SwiftUI detecta o acesso a essas propriedades e re-renderiza automaticamente. Não há `@Published`/`objectWillChange` manuais.

```swift
@MainActor @Observable
final class InterviewSessionViewModel {
    var questions: [String] = []      // muda -> View re-renderiza
    var isLoading = false
    private let generator: QuestionGenerator   // protocolo injetado
}

```

### 5.2 ViewModel → Serviços/Dados

O ViewModel depende de protocolos de Service, injetados no init (injeção de dependência simples), com uma implementação padrão real. Além disso, para o SwiftData, a lista de vagas pode usar `@Query` diretamente na View, enquanto escritas passam pelo `JobPostingStore` → Arquivo onde os objetos são criados e armazenados.

### 5.3 Navegação (AppRouter)

O AppRouter é um objeto `@Observable` no ambiente que guarda o estado de navegação (ex.: path de um NavigationStack ou uma rota condicional).
Os ViewModels/Views solicitam transições ao Router; o Router altera seu estado e o NavigationStack reage — mantendo a lógica de navegação fora das telas.

### 5.4 Resumo

* **View → ViewModel:** Chamadas de método (intents), Binding
* **ViewModel → View:** `@Observable` (re-render automático)
* **ViewModel → Services:** Protocolos + injeção de dependência
* **Services → Frameworks:** API nativa do framework
* **Resultado assíncrono → UI:** SwiftData `@Query` (leitura reativa)
* **Navegação:** AppRouter observável + NavigationStack

---

## 6. Pontos em aberto

Alguns pontos que precisam de maior investigação:

* Verificar quais APIs podem substituir o Foundation Models na análise das respostas.
* Sugestão de vagas baseada no perfil do usuário.
* Qual a melhor forma de analisar as métricas das respostas.
* Usuário conseguir ver as próprias respostas ao final da sessão.
* Poder fazer a entrevista em inglês e/ou traduzir o aplicativo.