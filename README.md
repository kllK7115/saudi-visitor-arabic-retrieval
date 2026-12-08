# Arabic Passage Retrieval for Visitors to Saudi Arabia

**Portfolio case study by Khalid**

Ask a question in everyday Arabic and retrieve one relevant passage from a documented collection. The notebook shows an Arabic summary, the issuing organization, and a link to the source. It declines to answer when the match is weak or ambiguous.

> **Example query** · شنطتي ما طلعت على السير بعد وصول الرحلة، وين أروح؟  
> In the recorded baggage example, semantic search retrieved the passage on delayed or missing checked baggage. Lexical search abstained.

![Evaluation comparison from the Arabic visitor retrieval project](evaluation_comparison.png)

## What was evaluated

The corpus contains **156 passages** across **15 topics**, drawn from **55 source links**. Both retrievers used the same 62 questions, including Saudi, Egyptian, Levantine, and Modern Standard Arabic formulations.

| Method | Correct in scope (58) | Incorrect in scope | Abstained in scope | Correctly abstained out of scope (4) |
| --- | ---: | ---: | ---: | ---: |
| Lexical baseline | 10 (17.2%) | 0 | 48 | 4 |
| Semantic retrieval | **35 (60.3%)** | 3 | 20 | 4 |

A correct in-scope result matches the single designated reference title. Semantic retrieval answered more questions and also gave three incorrect results. One false match confused a question about carrying another person's bag with a missing-baggage question. Four out-of-scope cases are too few to estimate reliable rejection in practice. At least one question informed lexical tuning, so these scores should be read as a project benchmark.

## How retrieval works

- **Lexical:** Normalize Arabic spelling, apply a small alias dictionary, and score overlap with passage titles and text.
- **Semantic:** Encode the query and passages with multilingual E5 Small on CPU through ONNX Runtime. Rank by cosine similarity and apply a minimum score and a top-two margin before displaying a result.
- **Source-backed display:** Show a stored Arabic summary and its publisher link. The notebook searches a snapshot of the corpus, so confirm time-sensitive details with the linked source.

## Run in Google Colab

1. Open [tourism_search.ipynb](tourism_search.ipynb) in Colab.
2. Upload [tourism_content.csv](tourism_content.csv) and [tourism_questions.csv](tourism_questions.csv) to the session folder. The question file enables evaluation.
3. Choose **Runtime → Run all**. The first semantic run downloads the pinned model files and installs missing dependencies. Enter an Arabic question in the last cell and type `خروج` to end the session.

See the [source catalog](tourism_sources.csv) and the [recorded per-question results](tourism_results.csv). The lexical run was replayed against the supplied corpus and matched the saved predictions. Semantic scores are from the supplied run. The original study was completed as a course team project.

[Multilingual E5 Small ONNX model](https://huggingface.co/Xenova/multilingual-e5-small)
