# AI-Powered LinkedIn Post Generator

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangChain](https://img.shields.io/badge/LangChain-LCEL-green)
![LangGraph](https://img.shields.io/badge/LangGraph-Multi--Agent-orange)
![Colab](https://img.shields.io/badge/Runs%20on-Colab%20T4-yellow)

An agentic content-generation system built with **LangChain** and **LangGraph**. The user
provides a topic and a target language. A **Router Agent** classifies the topic as Tech or
General, then conditionally hands the task over to a specialized **Writer Agent**, which
produces a polished LinkedIn post in the selected language.

## Demo

![Architecture](assets/Architecture.png)

Demo video: [Demo on Google Drive](https://drive.google.com/file/d/1kIIBYwiGfMF011wIGRXU3G4GiU9o3HHd/view?usp=sharing)

## System Architecture

The multi-agent graph contains three agents and one conditional handover edge:

| Component            | Responsibility                                                        |
|----------------------|-----------------------------------------------------------------------|
| Router Agent         | Classifies the topic as Tech or General using deterministic decoding  |
| Tech Writer Agent    | Generates professional posts for technology topics                    |
| General Writer Agent | Generates professional posts for business and general topics          |
| Conditional Handover | LangGraph edge that routes shared state to exactly one writer agent   |

## Workflow

1. The user submits a topic and a target language.
2. The Router Agent classifies the topic. Decoding is deterministic (greedy), so routing
   decisions are stable, reproducible, and auditable.
3. The conditional handover edge inspects the classification and forwards the shared state
   to the Tech Writer Agent or the General Writer Agent.
4. The selected Writer Agent generates the post in the requested language using sampling
   decoding for natural, varied prose.
5. The final state returns the post together with routing metadata (category, routed agent,
   latency) for full transparency.

## Routing Logic

| Condition                    | Destination Node | Agent Used           |
|------------------------------|------------------|----------------------|
| `category == "tech"`         | `tech_writer`    | Tech Writer Agent    |
| `category == "general"`      | `general_writer` | General Writer Agent |

## Output Requirements (Enforced and Validated)

Every generated post is checked against the specification:

- 2 to 4 short paragraphs
- Professional, engaging tone
- Ends with a thoughtful question or call-to-action
- Written in the user-selected language

![Validation Results](assets/validation_table.png)

## Demonstrated Examples

| Topic                      | Language | Routed To            | Paragraphs | Latency (Colab T4) |
|----------------------------|----------|----------------------|------------|--------------------|
| AI in Healthcare           | English  | Tech Writer Agent    | 2          | ~20 s              |
| Remote Work Productivity   | Bengali  | General Writer Agent | 2          | ~70 s              |

Additional routing evidence across six test cases is logged in
[`logs/routing_log.csv`](logs/routing_log.csv):

| Topic                          | Language | Category | Routed Agent         |
|--------------------------------|----------|----------|----------------------|
| AI in Healthcare               | English  | TECH     | Tech Writer Agent    |
| Remote Work Productivity       | Bengali  | GENERAL  | General Writer Agent |
| Cybersecurity Best Practices   | English  | TECH     | Tech Writer Agent    |
| Team Leadership Skills         | Spanish  | GENERAL  | General Writer Agent |
| The Future of Electric Vehicles| English  | TECH     | Tech Writer Agent    |
| Healthy Morning Routines       | Bengali  | GENERAL  | General Writer Agent |

### Sample Output (Tech, English)

> Artificial intelligence (AI) is revolutionizing healthcare, from improving diagnostics to
> enhancing patient outcomes. A recent study published in Nature Medicine found that AI
> algorithms can detect skin cancer with accuracy comparable to dermatologists...
>
> ...What steps do you think should be taken to ensure that AI in healthcare is both
> effective and ethically sound?

### Sample Output (General, Bengali)

![Bengali Demo](assets/demo_general_bengali.png)

## Project Structure

```text
linkedin-post-generator/
├── notebooks/
│   └── linkedin_post_generator.ipynb
├── assets/
│   ├── architecture.png
│   ├── demo_tech_english.png
│   ├── demo_general_bengali.png
│   └── validation_table.png
├── logs/
│   └── routing_log.csv
├── requirements.txt
└── README.md
```

## Running in Google Colab

1. Open the notebook and select **Runtime → Change runtime type → T4 GPU**.
2. Run all cells top to bottom. The first run downloads roughly 15 GB of model weights
   (one time, about 3–6 minutes on Colab).
3. Use the Gradio share link printed in the final cell for the live demo interface.

## Tech Stack

| Layer      | Technology                                                        |
|------------|-------------------------------------------------------------------|
| Agent graph| LangGraph (StateGraph, conditional edges)                         |
| Chains     | LangChain LCEL (prompts, output parsers)                          |
| LLM        | Qwen2.5-7B-Instruct, 4-bit NF4 quantization via bitsandbytes      |
| Hardware   | Google Colab T4 GPU (about 5.5 GB VRAM after quantization)        |
| Demo UI    | Gradio                                                            |

## Design Decisions

- **Deterministic router, creative writers.** The router uses greedy decoding so the same
  topic always routes the same way, which makes the system auditable. Writers use
  temperature 0.7 for natural prose.
- **Few-shot classification.** The router prompt includes labeled examples of both
  categories, which corrected ambiguous cases such as "Remote Work Productivity"
  (General, not Tech).
- **Shared state.** All agents read and write a single `AgentState` TypedDict, so routing
  metadata flows through the graph alongside the generated content.
- **Token budget for multilingual output.** Bengali tokenizes at roughly 3–4 tokens per
  word, so the writer pipeline uses a larger `max_new_tokens` budget to prevent
  truncated sentences.

## Limitations and Future Work

- Posts are generated in a single pass. Adding a critique-and-revise node would improve
  quality further.
- Classification is binary. The taxonomy can be extended with specialist writers
  (Finance, Health, Marketing) by adding nodes and edges, with no change to existing agents.
- Bengali prose quality is limited by the 7B open model. A hosted API model (Gemini, Groq)
  can replace the writer LLM by swapping one wrapper; the graph logic is unchanged.

## Troubleshooting

| Issue                | Solution                                                          |
|----------------------|-------------------------------------------------------------------|
| Out of memory        | Switch `MODEL_ID` to `Qwen/Qwen2.5-3B-Instruct`, drop quantization|
| Slow generation      | Reduce `max_new_tokens` in the writer pipeline                    |
| Truncated output     | Increase `max_new_tokens`; multilingual text needs more tokens    |
| Wrong routing        | Check the few-shot examples in the router system prompt           |

## License

MIT
