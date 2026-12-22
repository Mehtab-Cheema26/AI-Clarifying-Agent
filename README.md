# AI Clarifying Agent

**Team research prototype · January-April 2025**

A conversational AI prototype that analyzes **ambiguity, intent, and emotion** before generating a response. When a request lacks context, the agent asks a clarifying question, then uses the user's reply to give a more relevant answer.

This repository is the project showcase and research summary. The **[team implementation](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025)** contains the application, model code, and training notebooks.

**Tech stack:** Python · scikit-learn · Pandas · PyTorch · Hugging Face Transformers · Flask · Next.js · TypeScript · OpenAI API

## See it in action

[![Recorded conversation: the agent asks what kind of design the user needs](assets/clarification-demo.png)](https://youtu.be/j8gUzAow5j8?t=120)

**[Watch the full demo](https://youtu.be/j8gUzAow5j8)** · **[Jump to the conversation](https://youtu.be/j8gUzAow5j8?t=120)**

### A conversation from the recorded demo

The exchange below appears at approximately **2:10-2:55**. The first three turns are transcribed from the screen; the longer final answer is summarized.

| Turn | What happens |
| --- | --- |
| User | “Can you create me a unique design” |
| Agent asks for context | “Could you please clarify what type of unique design you're looking for? Are you thinking of a graphic design, a logo, an interior design, or something else? Let me know so I can assist you better!” |
| User clarifies | “I was thinking of an architectural design for my fourth year architecture course” |
| Agent answers | Gives architecture-specific guidance: check the course requirements, research precedents, choose a concept, sketch ideas, model the design, seek feedback, and consider materials and structural details. |

The missing information is the **type of design**. The example shows a clarification changing the subject and specificity of the answer; it does not establish the quality of the suggested design or a measured reduction in hallucinations.

## How the prototype works

```mermaid
flowchart TD
    U[User message] --> A[Ambiguity classifier]
    U --> I[Intent classifier]
    U --> S[Emotion classifier]
    A --> G[Response generator]
    I --> G
    S --> G
    U --> G
    H[Session conversation history] --> G
    G --> Q[Clarifying question or direct answer]
    Q --> F[User follow-up]
    F --> U
```

| Component | Implementation and purpose |
| --- | --- |
| Ambiguity detection | Random Forest using TF-IDF and engineered linguistic features, including pronouns, vague quantifiers, polysemy, and sentence structure. Flags requests that may need more context. |
| Intent classification | TF-IDF with a Linear SVC predicts the request's intent category. |
| Emotion classification | Fine-tuned `distilbert-base-uncased` predicts sadness, joy, love, anger, fear, or surprise in the checked-in pipeline. The code calls this the sentiment model. |
| Response generation | A Flask backend supplies the original message and classifier outputs to GPT-4 Turbo. Session history carries earlier turns into the response prompt. |
| Chat interface | A Next.js/TypeScript client sends messages and session IDs to the backend and displays responses. |

### Explore the implementation

These links point to the team revision reviewed for this showcase:

| Start here | What to inspect |
| --- | --- |
| [Backend and response generator](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/backend/app.py) | `ModelPipeline`, `ResponseGenerator`, prompt assembly, session history, and API routes. |
| [Ambiguity detector](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/backend/ambiguitydetector.py) | Feature extraction, Random Forest training, prediction, and ambiguity explanations. |
| [Intent training notebook](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/models/intent_classifier/intent_classifier.ipynb) | Dataset preparation, TF-IDF, Linear SVC, and classification reports. |
| [Emotion training notebook](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/models/sentiment_classifier/sentiment_classifier.ipynb) | Dataset splits, tokenization, DistilBERT fine-tuning, metric definitions, and saved outputs. |
| [Chat client](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/my-app/app/page.tsx) | Message handling and requests to `/generate_response` with a session ID. |

For setup, inspect the team's [backend dependencies](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/backend/requirements.txt) and [frontend package scripts](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/my-app/package.json). Running the full application also requires an OpenAI API key, NLP resources, and the emotion checkpoint expected at `backend/final_model_directory`; that checkpoint directory is absent from the reviewed tree. The notebook shows how it was trained and saved. This showcase is not a standalone runnable distribution.

## Evaluation: what the numbers measure

The paper and checked-in notebook describe **different label sets and evaluations**. Their scores should be read separately.

| Evidence | Evaluation context | Reported result |
| --- | --- | --- |
| [Emotion notebook, saved test output](https://github.com/CSC392-CSC492-Building-AI-ML-systems/emphatic-AI-Winter2025/blob/0708015c85760eb674e2749d8b7bfa997e040ef4/models/sentiment_classifier/sentiment_classifier.ipynb) | Six emotion labels; Hugging Face [`emotion`](https://huggingface.co/datasets/dair-ai/emotion) dataset; 16,000 training, 2,000 validation, and **2,000 test** examples. | **92.35% test accuracy; 0.8740 test macro-F1.** Macro-F1 averages the six class F1 scores equally. |
| [Paper, section 3.2 / table 2](View%20of%20Building%20an%20Emphatic%20AI%20Coach%20%26%20Agent.pdf) | A separate three-class sentiment validation report: negative (30), neutral (32), positive (30), **92 examples total**, described in the paper's synthetic-data evaluation. | Approximately **91.7% validation accuracy**; **per-class F1 0.91-0.92**. This is not a single documented 0.92 test macro-F1 score. |

The notebook selects its checkpoint using validation accuracy and reports macro-F1 on the test split. A comparable baseline result is not recorded alongside these results. Neither classifier result measures the quality of the complete conversational agent.

Separately, section 3.4 of the paper reports a **500-query pipeline evaluation**: clarification was identified as needed in 78% of ambiguous cases, while unnecessary clarification was avoided in 92% of clear cases. Those are paper-reported rates; per-query labels and predictions for reproducing that evaluation were not found in the reviewed repository. No end-to-end safety, hallucination-reduction, or user-satisfaction improvement is established here.

## Research and presentation

- **[Building an Emphatic AI Coach & Agent - paper (PDF)](View%20of%20Building%20an%20Emphatic%20AI%20Coach%20%26%20Agent.pdf)** — Dev Vora, Dev Shah, Tanish Roy, Mehtab Cheema, and Saadullah Shahzad.
- **[Project presentation post](https://www.linkedin.com/posts/cheemamehtab_this-week-i-got-to-present-in-front-of-hundreds-activity-7311956497075171329-YQHp)** — AI Tinkerers presentation, March 2025.

## Scope and limitations

The research explores when clarification can make conversations more useful. Improved steerability and fewer unsupported assumptions are goals, rather than demonstrated guarantees. Synthetic ambiguity/intent data may not represent real user requests, and the prototype targets English text.

Session state is held in backend memory. The current clarification heuristic treats a reply to a previous clarifying question as ready for an answer, even if ambiguity remains. Classifier mistakes, heuristic decisions, and response generation can therefore all affect the conversation. Further work would need reproducible end-to-end evaluation, stronger handling of repeated ambiguity, and user studies.
