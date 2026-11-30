# Day 1: Understanding Generative AI

## 1. What are AI and generative AI?

**Artificial Intelligence (AI)** is the broad field of building systems that perform tasks that normally require human intelligence, such as perception, reasoning, planning, and decision-making.

**Generative AI** is a branch of AI that creates new content in a form similar to its training data. It can generate text, code, images, audio, video, and 3D objects.

```text
AI
└── Machine Learning
    └── Deep Learning
        ├── Traditional predictive models
        └── Generative models
            ├── Large language models
            ├── Image models
            ├── Audio/video models
            └── Multimodal models
```

The "fuss" is about a practical shift: increasingly capable systems can now work with natural language and generate useful output across many domains.

## 2. What components are involved?

A modern generative AI application usually contains several parts:

| Component | Purpose |
| --- | --- |
| Foundation model | Generates predictions or content after learning patterns from large datasets |
| Training data | Provides examples used to teach the model |
| Training infrastructure | Supplies the GPUs, distributed compute, storage, and software used to train or adapt a model |
| Model weights | Store the learned parameters of a trained model |
| Context window | Defines how much input the model can process at one time |
| Prompt or instructions | Describes the task and desired output |
| Retrieval system | Supplies relevant external facts or documents at runtime |
| Tools and APIs | Let the model perform actions or access systems |
| Application layer | Provides chat, search, document, workflow, or coding interfaces |
| Guardrails | Add safety, access control, validation, and policy checks |
| Evaluation system | Measures correctness, quality, cost, latency, and harmful behavior |

The model is only one component. Reliable applications require data, orchestration, security, evaluation, and clear system boundaries.

## 3. What is the big thing?

Generative AI makes it easier to turn **intent expressed in natural language** into useful artifacts:

- Text: summaries, explanations, drafts, and translations
- Code: implementation, tests, documentation, and debugging assistance
- Images: ideation, editing, and visual design
- Data: classification, extraction, transformation, and synthetic examples
- Knowledge work: search, question answering, and research assistance
- Software workflows: agents that plan, use tools, and execute multi-step tasks

Its biggest impact may come from reducing the cost of routine creation and analysis, not from replacing every human expert.

## 4. Why is it famous?

It became widely visible because several capabilities arrived together:

1. Natural-language interfaces made powerful tools easy to use.
2. Foundation models are reusable across many tasks.
3. They generate plausible output without manually programming every rule.
4. Cloud APIs made advanced models broadly accessible.
5. It appears useful in everyday work, from writing and coding to learning and design.
6. Investment in chips, data centers, research, startups, and applications accelerated adoption.

The excitement is real, but so are limitations. Outputs can be incorrect, biased, expensive, difficult to reproduce, or unsafe when used without oversight.

## 5. What is happening currently?

Generative AI is moving through several stages:

- Commercial products are being integrated into search, office tools, development environments, and customer support.
- Organizations are building retrieval and internal-knowledge applications.
- Teams are experimenting with AI agents that call APIs and perform multi-step work.
- Multimodal systems increasingly accept and generate combinations of text, images, audio, and video.
- Open and closed models compete on quality, cost, speed, privacy, and deployment flexibility.
- Governments and companies are defining rules, standards, and controls.
- Practitioners are learning that evaluation and system design often matter more than simply changing the prompt.

At present, the main challenge is converting impressive demonstrations into trustworthy production systems.

## 6. What is going to happen?

No prediction is certain, but several trends are likely:

- Models will become more capable, efficient, and multimodal.
- AI will become embedded in existing products rather than appearing only as separate chat tools.
- Specialized models and small models will run more workloads on devices or in private environments.
- Human review will remain important for high-impact decisions.
- Organizations will use smaller, curated knowledge bases with retrieval and strict access controls.
- Evaluation, security, privacy, provenance, and governance will become core engineering concerns.
- Job tasks will change unevenly: some tasks will be automated, others augmented, and new roles will emerge.

Progress may be uneven. More capability does not automatically mean safe, cheap, or reliable adoption.

## 7. Is it the end of software development by engineers?

No. It changes how software is designed and built, but it does not eliminate the need for engineers.

AI can accelerate:

- Boilerplate implementation
- Code exploration
- Test generation
- Refactoring
- Documentation
- Debugging suggestions
- Prototyping

Human engineers remain responsible for:

- Understanding requirements and trade-offs
- Designing systems and interfaces
- Making security and architectural decisions
- Verifying behavior
- Reviewing generated code
- Integrating systems
- Operating and monitoring services
- Owning accountability

The role may move from writing every line manually toward specifying, reviewing, testing, integrating, and improving systems.

## 8. What should be done, and how?

Start with a practical learning and implementation path:

1. Learn the basics of Python, APIs, data, machine learning, and software engineering.
2. Understand the difference between prompting, context engineering, retrieval, fine-tuning, and agents.
3. Use one or more hosted models through their APIs.
4. Build a small application around a real problem.
5. Supply relevant context instead of sending sensitive or unnecessary data.
6. Add input validation, output checks, logging, authentication, and rate limits.
7. Build a test set of representative queries and expected behavior.
8. Measure quality, cost, latency, and failure cases.
9. Iterate with observability and human feedback.
10. Deploy only after assessing security, privacy, reliability, and regulatory requirements.

A useful first project is a small document assistant that retrieves approved documents and answers questions with citations. It introduces the core concepts without requiring model training.

## 9. How should we embrace the change?

Adopt AI as a capability, not an unquestioned authority:

- Use it to increase understanding, not avoid learning.
- Verify important facts and generated code.
- Protect secrets and intellectual property.
- Keep human accountability for consequential decisions.
- Learn from examples, but develop your own judgement.
- Document assumptions and limitations.
- Combine AI tools with conventional software and deterministic logic.
- Treat every external model as a component with measurable behavior.
- Share standards and review processes across teams.

The most effective posture is **augmented competence**: humans become faster and more capable while retaining responsibility.

## 10. Other thoughts

- **A model is probabilistic.** It predicts likely text or signals; it does not inherently guarantee truth.
- **Generation is not understanding.** Fluent output can still contain false or unsupported claims.
- **Context matters.** Useful answers often depend on the right information, tools, constraints, and instructions.
- **Evaluation matters more than demos.** Reliability must be measured against realistic tasks.
- **AI literacy is important.** Users need to understand prompting, source quality, bias, privacy, and limitations.
- **Good engineering principles still apply.** Versioning, testing, access control, monitoring, incident response, and documentation remain essential.
- **The goal is not "AI everywhere."** The goal is to use AI only where it provides measurable value and manageable risk.

## 11. What are the learning objectives for Day 1?

By the end of this day, you should be able to:

- Explain the difference between AI, machine learning, deep learning, and generative AI.
- Identify the major components of a generative AI system.
- Distinguish a model, a prompt, an application, and an AI agent.
- Describe the difference between training and inference.
- Explain why model responses can be useful but not always factual.
- Recognize hallucinations, bias, privacy risks, and security risks.
- Compare prompting, retrieval, fine-tuning, and tool use at a high level.
- Choose suitable and unsuitable uses for generative AI.
- Sketch a basic architecture for a small AI application.
- Form a set of questions to evaluate a proposed AI solution.

This is an orientation day, not a day for memorizing algorithms or frameworks.

## 12. How did the field evolve?

The path to modern generative AI includes several major stages:

| Stage | Main idea |
| --- | --- |
| Expert systems | Encode rules and knowledge directly |
| Classical machine learning | Learn patterns from structured features and data |
| Deep learning | Learn representations through multi-layer neural networks |
| Transformers | Use attention to relate words or other parts of a sequence |
| Pretrained foundation models | Learn general patterns from large datasets before adapting to tasks |
| Instruction-tuned models | Train models to follow user instructions and produce useful responses |
| Retrieval-augmented systems | Ground model responses in external, curated information |
| Agentic systems | Give models tools and enable multi-step actions |
| Multimodal systems | Process and generate combinations of text, images, audio, and video |

The transformer architecture was especially important because it scaled efficiently and enabled models to learn from large amounts of varied data.

## 13. What types of generative AI systems exist?

Common categories include:

- **Text models:** Write, summarize, translate, extract, and classify language.
- **Code models:** Generate, explain, refactor, test, and search code.
- **Image models:** Create and edit images from text or existing visual inputs.
- **Speech models:** Recognize speech and synthesize natural-sounding audio.
- **Video models:** Generate or transform video sequences.
- **Embedding models:** Convert text or other media into numerical representations for search and comparison.
- **Multimodal models:** Process two or more input or output formats.
- **Diffusion models:** Generate data by learning to reverse a noise process.
- **Large language models (LLMs):** Predict text and perform language-based tasks by learning patterns from large datasets.

Different models have different strengths, costs, and deployment requirements. A large general model is not automatically the best choice for every task.

## 14. What happens during training and inference?

### Training

Training teaches a model to adjust internal parameters based on examples. It may involve:

1. Collecting and cleaning data.
2. Preparing tokens or features.
3. Initial pretraining.
4. Instruction tuning or preference training.
5. Safety and behavior evaluation.
6. Deployment and monitoring.

Training a foundation model requires substantial data, compute, energy, expertise, and governance.

### Inference

Inference is when a trained model receives input and generates an output:

```text
User request
  -> Application validation
  -> Context and instructions
  -> Model
  -> Post-processing
  -> Tool action or final response
```

Most application developers work primarily with inference and model adaptation rather than pretraining from scratch.

## 15. What do important LLM terms mean?

| Term | Meaning |
| --- | --- |
| Token | A piece of text used by a model for processing |
| Context window | Maximum context available to a model in one request |
| Prompt | Instructions or input supplied to produce an output |
| System instruction | High-level instructions that guide model behavior |
| Temperature | A setting that influences the randomness of generated output |
| Grounding | Connecting a response to relevant supplied evidence or trusted data |
| Hallucination | A confident response that is false, unsupported, or invented |
| Embedding | A numerical representation of the meaning or structure of text or media |
| Vector database | A system that stores and searches embeddings |
| Inference | Running a trained model to generate a result |
| Fine-tuning | Continuing model training on a smaller, task-specific dataset |
| Model weights | The learned parameters of a model |

The same word can have different meanings in different tools and organizations, so clarify terminology in each project.

## 16. What is the difference between prompting, retrieval, fine-tuning, and agents?

| Approach | What it changes | Best used when |
| --- | --- | --- |
| Prompting | Instructions and input format | A task can be described clearly |
| Retrieval (RAG) | Knowledge available at runtime | Answers need current or private information |
| Fine-tuning | Model behavior or patterns | The model has a stable, repeated style or task |
| Tool use | Actions and external data access | The model needs an API, database, calculator, or application |
| Agent | Planning and tool orchestration | Work requires multiple coordinated steps |

Prefer the simplest solution. Prompting may be sufficient; retrieval is often useful for knowledge; fine-tuning is not always required.

## 17. What is a basic AI application architecture?

```text
                    ┌───────────────┐
                    │  User input   │
                    └──────┬────────┘
                           │
                    ┌──────▼────────┐
                    │ Authentication│
                    │ and validation│
                    └──────┬────────┘
                           │
              ┌────────────▼────────────┐
              │ Application/orchestrator│
              └─┬───────────┬───────────┘
                │           │
        ┌───────▼──┐  ┌─────▼──────┐
        │ Retrieval│  │ Tools/APIs │
        └───────┬──┘  └─────┬──────┘
                │           │
              ┌─▼───────────▼─┐
              │  LLM or model │
              └───────┬───────┘
                      │
              ┌───────▼────────┐
              │ Validation/logs│
              └───────┬────────┘
                      │
              ┌───────▼────────┐
              │   Response     │
              └────────────────┘
```

A production application also needs monitoring, evaluation, access controls, rate limits, cost controls, audit logs, and incident procedures.

## 18. What are the main risks?

- **Hallucinations:** Fabricated facts or unsupported conclusions.
- **Bias:** Unequal or harmful behavior toward people or groups.
- **Prompt injection:** Untrusted content instructing a model to ignore rules or expose data.
- **Data leakage:** Sensitive information entering prompts, logs, or training datasets.
- **Copyright and licensing issues:** Generated or supplied content may have usage restrictions.
- **Over-reliance:** Users may accept incorrect output without checking it.
- **Automation mistakes:** Agents may perform irreversible or incorrect actions.
- **Security exposure:** Model integrations may provide access to databases or external systems.
- **Cost and latency:** Large or repeated calls can be expensive or slow.
- **Opaque decisions:** It may be difficult to explain or reproduce model behavior.
- **Compliance issues:** Systems may need to meet sector, privacy, or residency requirements.

Risk depends on the task: drafting an email is different from approving a loan or diagnosing a medical condition.

## 19. How should a responsible first prototype work?

Use this lightweight process:

1. Define one user, one task, and one measurable outcome.
2. List the information the application is allowed to use.
3. Keep sensitive data out of prompts and logs unless explicitly approved.
4. Create a small set of realistic test questions.
5. Establish what a correct, incomplete, or unsafe answer looks like.
6. Add source attribution where facts matter.
7. Add validation before the model is allowed to call tools.
8. Require confirmation for high-impact or irreversible actions.
9. Record failures, costs, and response latency.
10. Test for prompt injection, misuse, bias, and leakage.
11. Compare the result with a conventional or manual baseline.
12. Review whether the AI component provides enough value to justify its risk.

Use deterministic checks for tasks that need exact outcomes. AI is not the right component for every calculation or business rule.

## 20. What is a good first hands-on exercise?

Build a small "company handbook assistant" using documents you are allowed to use.

The minimum system should:

- Accept a natural-language question.
- Retrieve relevant approved documents.
- Send the question and retrieved excerpts to a model.
- Ask for a concise answer and source citations.
- Return "I don't know" when evidence is insufficient.
- Log the question, sources, response, and latency.
- Keep a test set of answered and unanswered questions.

This exercise introduces prompting, retrieval, embeddings, application code, evaluation, and guardrails without requiring model training.

Suggested implementation stages:

1. Prepare and chunk a few documents.
2. Create embeddings for the chunks.
3. Build a simple vector search.
4. Connect retrieval to the model.
5. Add citations and refusal behavior.
6. Write automated tests for common questions.
7. Test a malicious or irrelevant question.
8. Measure answer quality, cost, and latency.

## 21. Which questions should we ask before adopting AI?

**Problem**

- Is AI necessary, or would a rule, search, or simpler model work better?
- What decision or task should improve?
- How will success be measured?

**Data**

- Where does the data come from?
- Is it authorized, accurate, private, and retained appropriately?
- Can the system work with incomplete or outdated data?

**User experience**

- How does the user verify the result?
- What happens when the model is wrong or unavailable?
- Should the user confirm actions?

**Operations**

- Who monitors quality and cost?
- How are failures reported and corrected?
- How are prompts, models, and dependencies versioned?

**Governance**

- Who is accountable for an incorrect result?
- Are domain experts reviewing high-impact behavior?
- Does the use meet legal, organizational, and licensing requirements?

## 22. A beginner's Day 1 reading checklist

- [ ] AI and generative AI
- [ ] Machine learning, deep learning, and foundation models
- [ ] Training and inference
- [ ] Tokens and context windows
- [ ] Prompts and system instructions
- [ ] Embeddings and semantic search
- [ ] Retrieval-augmented generation
- [ ] Fine-tuning and tool use
- [ ] Agents
- [ ] Multimodal models
- [ ] Hallucinations and grounding
- [ ] Prompt injection
- [ ] Data privacy and leakage
- [ ] Bias and harmful use
- [ ] Evaluation and observability
- [ ] Human-in-the-loop operation
- [ ] Responsible and measurable adoption

You do not need to understand every implementation detail on Day 1. The goal is to build a durable mental model and know what to study next.
