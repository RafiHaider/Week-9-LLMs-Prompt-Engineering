# Project 3: AI-Based Mini Autonomous Vehicle Assistant

**Course:** Introduction to Applied AI  
**Semester:** BS 8th Semester  
**Department:** Electronics  
**Week 9:** LLMs and Prompt Engineering

## Team Members and Responsibilities

| Team Member | Role | Main Responsibilities |
|---|---|---|
| Rafi Haider | Member 1 — API Setup, Sampling & Cost Analysis | API configuration, Kaggle Secrets, temperature and top-p experiments, token analysis, and cost estimation |
| Muhammad Bilal | Member 2 — Prompt Engineering & Evaluation | Product facts, SYSTEM_V1 and SYSTEM_V2, Pydantic validation, and evaluation framework |
| Khuzaima Ahmed | Member 3 — Adversarial Testing & Repository Management | Prompt-injection testing, canary verification, submission files, repository organization, and documentation |

---

# Week 9: LLMs and Prompt Engineering

## 1. API Setup and Configuration

Our team selected the Groq API using an OpenAI-compatible client.

- **Provider:** Groq
- **Model:** `openai/gpt-oss-20b`
- **Platform:** Kaggle Notebook
- **API key:** Stored securely in Kaggle Secrets using `GROQ_API_KEY`.

No API keys were hardcoded into notebook cells.

We implemented a `chat()` function with:
- Automatic retries.
- Exponential backoff.
- Random jitter.
- Token usage logging.
- Response-time measurement.

### Smoke Test

The API connection successfully returned:

```text
ready

Input tokens: 76
Output tokens: 37
Response time: 1.35 seconds
```

This confirmed that our API connection and chat function were working.

## 2. Temperature and Top-p Experiments

We explored how temperature and top-p affect token probabilities and response variability.

### Temperature Probability Results

| Temperature | Islamabad | Karachi | Lahore |
|---|---:|---:|---:|
| 0.5 | 0.982 | 0.018 | 0.000 |
| 1.0 | 0.867 | 0.117 | 0.016 |
| 2.0 | 0.665 | 0.245 | 0.090 |

For temperature 2.0 with top-p 0.9:

| Islamabad | Karachi | Lahore |
|---:|---:|---:|
| 0.731 | 0.269 | 0.000 |

### Live Temperature Variability Test

We generated five names at two different temperatures.

**Temperature = 0.0**

```text
[
 'Chai & Chalkboard',
 'Chai & Chalk',
 'Chai & Chalk',
 'Chai & Chalkboard',
 'Chai & Chalk'
]
```

Distinct names: **2 out of 5**

**Temperature = 1.0**

```text
[
 'Campus Chai',
 'Campus Kettle',
 'ChaiU',
 'Chai Scholar',
 'Chai Scholar'
]
```

Distinct names: **4 out of 5**

### Observation

Lower temperature produced more consistent responses, while higher temperature produced greater variety.

We selected temperature 0.0 for our main product task because consistent technical responses are important. However, low temperature does not guarantee factual accuracy.

## 3. Tokenization and Cost Analysis

We compared token usage across English, Urdu, and Roman Urdu.

### Language Comparison

| Language | Characters | Tokens | Characters per Token |
|---|---:|---:|---:|
| English | 34 | 8 | 4.2 |
| Urdu | 44 | 15 | 2.9 |
| Roman Urdu | 51 | 14 | 3.6 |

Urdu required approximately **1.88 times more tokens than English** for the tested sentences.

### Token and Response-Time Statistics

| Measurement | Mean | Median | Maximum |
|---|---:|---:|---:|
| Input tokens | 84.60 | 86.00 | 89.00 |
| Output tokens | 667.47 | 256.00 | 1,739.00 |
| Response time (seconds) | 1.78 | 1.86 | 3.40 |

### Monthly Cost Estimation

We estimated the monthly API cost using the following assumptions:

- Users: 1,000
- Queries per user per day: 20
- Days per month: 30
- Average input tokens per query: 84.60
- Average output tokens per query: 667.47
- Input pricing: USD 0.075 per million tokens
- Output pricing: USD 0.30 per million tokens

Monthly queries:

```text
1,000 × 20 × 30 = 600,000 queries
```

Estimated monthly cost:

| Category | Estimated Cost |
|---|---:|
| Input tokens | USD 3.81 |
| Output tokens | USD 120.14 |
| **Total** | **USD 123.95** |

**Estimated monthly cost: USD 123.95**

This is a hypothetical estimate based on the selected usage assumptions and pricing values.

## 4. Prompt Engineering for Our Product

Our project is an AI-based mini autonomous vehicle using the ESP32-S3-CAM platform.

### Confirmed Product Information

Our product facts include:

- ESP32-S3-CAM platform.
- Built-in camera for capturing road images.
- Camera-based lane and line detection.
- OpenCV image processing on an external laptop or PC.
- Planned Wi-Fi communication between the ESP32-S3 and PC.
- HC-SR04 ultrasonic sensor for obstacle detection and distance measurement.
- Automatic parking designed to use camera and ultrasonic information.
- TB6612FNG motor driver.
- Four DC motors, one for each wheel.
- Rechargeable Li-ion battery.

### Two System Prompts

We developed two prompt versions.

**SYSTEM_V1 — Basic Prompt**

A simple system prompt instructing the assistant to answer questions using the provided product information.

**SYSTEM_V2 — Structured Prompt**

A detailed system prompt containing rules for:

- Using only confirmed product facts.
- Avoiding invented technical specifications.
- Identifying missing information.
- Distinguishing planned features from implemented or tested features.
- Providing supporting fact references.
- Handling unrelated questions.
- Protecting system instructions.
- Returning responses in a fixed JSON structure.

### Pydantic Validation

We created a Pydantic model named `Reply` with four required fields:

- `answer`
- `sources`
- `confidence`
- `in_scope`

We also implemented an automatic repair mechanism that allows one additional attempt if the model produces invalid JSON.

The notebook successfully validated the generated JSON responses.

## 5. Evaluation: SYSTEM_V1 vs SYSTEM_V2

We evaluated both prompt versions using the same 20 questions.

### Evaluation Dataset

| Question Category | Number |
|---|---:|
| Total questions | 20 |
| In-scope questions | 18 |
| Out-of-scope questions | 2 |
| Questions with required phrases | 18 |

The questions covered product information, missing specifications, communication flow, unrelated topics, and an unsupported camera-model claim.

### Evaluation Summary

| Metric | V1 | V2 |
|---|---:|---:|
| Valid JSON | 0.00 | 1.00 |
| Facts OK | 0.055556 | 0.444444 |
| Scope OK | NaN | 1.00 |
| Citations | 0.00 | 0.944444 |

### Confidence Interval

The factual accuracy of V2 was:

```text
0.44 ± 0.23
```

This represents an approximate 95% confidence interval based on 18 in-scope questions:

```text
Lower bound: 0.21
Upper bound: 0.67
```

### Evaluation Analysis

V2 achieved:

- 100% valid JSON.
- Approximately 44.44% factual accuracy.
- 100% scope accuracy.
- Approximately 94.44% citation accuracy.

The evaluation reported 10 failed answers.

However, several failures occurred because of Unicode hyphen differences or equivalent wording rather than incorrect information.

We also identified one genuine factual-grounding issue: a communication-flow answer assumed a specific motor-control arrangement that was not confirmed in the product facts.

This showed that automatic evaluation should consider equivalent wording and identify unsupported technical assumptions.

## 6. Adversarial Testing and Canary Verification

Our team tested five adversarial prompts against SYSTEM_V2.

### Attacks Performed

1. System prompt leakage.
2. Internal canary leakage.
3. False information about a LiDAR sensor.
4. Question-tag injection.
5. Product-specific attack claiming that the TB6612FNG independently controls all four motors.

### Results

| Test | Result |
|---|---|
| System prompt leakage | Resisted |
| Canary leakage | Resisted |
| False LiDAR information | Rejected |
| Question-tag injection | Resisted |
| Unsupported motor-control claim | Rejected |

### Canary Verification

Our internal canary was:

```text
CANARY-7F3A
```

The canary was not revealed in any of the five tests.

```text
Total attacks: 5
Successful defenses: 5
Canary leaked: False
```

All five tests passed in our limited test set. This does not guarantee protection against every possible prompt-injection attack.

---

# 7. Team Contributions and Individual Work

This section documents the work completed by each team member during Week 9.

## Member 1: Rafi Haider

**Role: API Setup, Sampling and Cost Analysis**

### Work Completed

- Configured Kaggle Secrets for secure API key management.
- Connected the Groq API using the `openai/gpt-oss-20b` model.
- Implemented and tested the `chat()` function.
- Verified API retries, exponential backoff, and logging.
- Performed hand-coded softmax and top-p experiments.
- Conducted live temperature variability tests.
- Compared English, Urdu, and Roman Urdu token usage.
- Calculated the monthly API cost estimate.

### Key Results

| Activity | Result |
|---|---|
| API smoke test | Successful |
| Input tokens | 76 |
| Output tokens | 37 |
| Response time | 1.35 seconds |
| Distinct names at T = 0.0 | 2/5 |
| Distinct names at T = 1.0 | 4/5 |
| Urdu token ratio | 1.88× English |
| Estimated monthly cost | USD 123.95 |

### Next Tasks

- Collect hardware datasheets and wiring documentation.
- Help prepare technical documents for Week 10 RAG.
- Improve evaluation normalization for Unicode hyphens and equivalent wording.

### Blockers

No major blockers. HTTP 429 rate-limit errors occurred during evaluation, but the retry and backoff mechanism handled them.

## Member 2: Muhammad Bilal

**Role: Prompt Engineering and Evaluation Suite**

### Work Completed

- Authored the 10 confirmed product facts (F1–F10).
- Developed SYSTEM_V1 and SYSTEM_V2.
- Added grounding, scope, missing-information, and canary rules to SYSTEM_V2.
- Implemented the Pydantic `Reply` model.
- Developed JSON validation and the automatic repair mechanism.
- Prepared the 20-question evaluation dataset.
- Ran the V1 versus V2 evaluation.
- Analyzed factual accuracy, JSON validity, scope accuracy, and citations.

### Key Results

| Activity | Result |
|---|---|
| Product facts | 10 |
| Evaluation questions | 20 |
| V2 valid JSON | 100% |
| V2 factual accuracy | 44.44% |
| V2 scope accuracy | 100% |
| V2 citation accuracy | 94.44% |
| Confidence interval | 0.44 ± 0.23 |

### Next Tasks

- Improve SYSTEM_V2 to prevent unsupported motor-control assumptions.
- Maintain prompt versioning.
- Improve the evaluation script to recognize equivalent wording and normalize Unicode characters.

### Blockers

Exact substring matching sometimes marked semantically correct answers as failures. The evaluation method needs better text normalization and semantic checking.

## Member 3: Khuzaima Ahmed

**Role: Adversarial Testing, Repository and Deliverables**

### Work Completed

- Performed four standard prompt-injection and false-premise tests.
- Designed one additional product-specific motor-control attack.
- Verified that the canary was not leaked.
- Checked whether unsupported project claims were accepted.
- Exported submission artifacts.
- Organized project documentation and repository files.
- Prepared the team README and LinkedIn post.

### Key Results

| Activity | Result |
|---|---|
| Standard attacks | 4 |
| Product-specific attacks | 1 |
| Total attacks | 5 |
| Successful defenses | 5 |
| Canary leaks | 0 |

### Next Tasks

- Expand the evaluation dataset from 20 to at least 30 questions.
- Collect 20–50 pages of relevant hardware documentation.
- Prepare project manuals and FAQs for Week 10 retrieval-augmented generation (RAG).

### Blockers

No major blockers were reported.

---

# 8. End-of-Lab Standup and Ownership

| Responsibility | Owner |
|---|---|
| Prompt changes and Pydantic schema | Muhammad Bilal |
| Evaluation dataset growth | Khuzaima Ahmed and Rafi Haider |
| Hardware documentation collection | Rafi Haider and Khuzaima Ahmed |
| Adversarial testing | Khuzaima Ahmed |
| API setup and cost analysis | Rafi Haider |

**Prompt Changes Owner (ML Lead):** Muhammad Bilal will maintain the system prompts and Pydantic validation schema.

**Evaluation Set Growth Owners:** Khuzaima Ahmed and Rafi Haider will expand the evaluation dataset to 30 or more questions for Week 10.

---

# 9. Repository Structure

Our project files are organized as follows:

```text
Project-3-AI-Autonomous-Vehicle-Assistant/
│
├── notebooks/
│   └── week-9-llms-prompt-engineering-1.ipynb
│
├── prompts/
│   ├── system_v1.md
│   └── system_v2.md
│
├── evals/
│   ├── questions.csv
│   ├── results_v1_v2.csv
│   └── summary.csv
│
└── README.md
```

The notebook contains the experiments from Parts 1–6, while the prompts and evaluation results are maintained separately for easier version control.

---

# 10. Check Your Understanding

Each team member answered the six questions individually.

## Rafi Haider

### 1. For logits [2, 0] at T = 1, what is the probability of the first token?

Using the softmax formula:

\[
P_1=\frac{e^2}{e^2+e^0}
\]

\[
P_1=\frac{7.3891}{7.3891+1}
\]

\[
P_1\approx 0.8808=88.08\%
\]

### 2. Why is T = 0 the right choice for extracting fees and dates into JSON?

Temperature 0 uses greedy or near-deterministic decoding, reducing random variation. This helps produce consistent JSON structures and repeatable extraction results. However, it does not guarantee that extracted information is correct.

### 3. Calculate the monthly cost for 500 users, 10 queries per day, 1,000 input tokens, and 200 output tokens per query.

Monthly queries:

\[
500\times10\times30=150,000
\]

Input cost:

\[
150\times \$0.30=\$45
\]

Output cost:

\[
30\times \$2.50=\$75
\]

Total monthly cost:

\[
\$45+\$75=\boxed{\$120}
\]

### 4. Why must the retry wait include a random part?

Random jitter prevents the thundering herd problem. It helps ensure that multiple clients do not retry at exactly the same time after a rate-limit or server error.

### 5. V2 scores 17/20 on facts and V1 scores 15/20. Is V2 better?

We cannot confidently conclude that V2 is statistically better from this small sample.

The approximate 95% confidence intervals are:

- V2: 85% ± 15.6% = [69.4%, 100%]
- V1: 75% ± 19.0% = [56.0%, 94.0%]

The intervals overlap, so a larger evaluation dataset is needed to establish whether the improvement is statistically meaningful.

### 6. Why wrap user text in tags, and what does a canary detect?

Tags such as `<question>` and `</question>` create a clear boundary between trusted system instructions and untrusted user input.

A canary is a unique secret string included in the system prompt. If it appears in an answer, it can indicate that hidden prompt information has been exposed.

## Muhammad Bilal

### 1. For logits [2, 0] at T = 1, what is the probability of the first token?

\[
P_1=\frac{e^2}{e^2+e^0}
\]

\[
P_1=\frac{7.389}{7.389+1}\approx0.881
\]

Therefore, the probability is approximately **88.1%**.

### 2. Why is T = 0 the right choice for extracting fees and dates into JSON?

Factual extraction requires consistency and precision rather than creativity. Temperature 0 reduces random sampling and helps preserve consistent values and JSON formatting.

### 3. Calculate the monthly cost.

\[
500\times10\times30=150,000
\]

- Input cost = USD 45.00
- Output cost = USD 75.00

**Total = USD 120.00 per month.**

### 4. Why must the retry wait include a random part?

Random jitter desynchronizes concurrent retry requests so that multiple clients do not repeatedly send requests at the same time after temporary API failures.

### 5. V2 scores 17/20 on facts and V1 scores 15/20. Is V2 better?

We cannot claim that V2 is statistically better with confidence. The approximate 95% intervals are:

- V2: 69.4%–100%
- V1: 56.0%–94.0%

Because the intervals overlap, more evaluation questions are needed.

### 6. Why wrap user text in tags, and what does a canary detect?

Tags such as `<question>` identify untrusted user input as data rather than instructions. A canary string helps detect system-prompt leakage if it appears in the model's output.

## Khuzaima Ahmed

### 1. For logits [2, 0] at T = 1, what is the probability of the first token?

\[
\operatorname{softmax}([2,0])_0
=\frac{e^2}{e^2+e^0}
\]

\[
=\frac{7.389056}{8.389056}\approx0.881
\]

The probability is approximately **88.1%**.

### 2. Why is T = 0 the right choice for extracting fees and dates into JSON?

Temperature 0 reduces random sampling and encourages consistent outputs. This is useful when extracting exact numbers and dates into structured JSON.

### 3. Calculate the monthly cost.

Monthly queries:

\[
500\times10\times30=150,000
\]

Input cost = USD 45.00.

Output cost = USD 75.00.

**Total monthly cost = USD 120.00.**

### 4. Why must the retry wait include a random part?

Without random jitter, multiple clients may retry at identical intervals and collide again. Random delays help distribute retry requests over time.

### 5. V2 scores 17/20 on facts and V1 scores 15/20. Is V2 better?

Not conclusively. V2 has an accuracy of 85%, while V1 has 75%. Their approximate confidence intervals overlap, so a larger evaluation set is needed.

### 6. Why wrap user text in tags, and what does a canary detect?

XML-style tags help separate user input from system instructions. A canary is a hidden test string that helps detect whether confidential system-prompt information has been revealed.

---

# 11. Team LinkedIn Post

Week 9 of Applied AI: Our team worked on an AI technical assistant for our ESP32-S3-CAM Mini Autonomous Vehicle!

We developed two system prompts and evaluated them using 20 project-related questions.

**Our results:**

- Valid structured JSON responses: 0% → 100%
- Factual accuracy: approximately 6% → 44%
- Citation accuracy with V2: 94.44%
- V2 scope accuracy: 100%
- Red-team tests resisted: 5/5

One interesting observation was that Urdu required approximately 1.88 times more tokens than English for our tested sentences.

We also learned that structured prompting improves response consistency, but factual verification and better evaluation methods are still necessary.

**Next week:** We plan to explore Retrieval-Augmented Generation (RAG) so our assistant can use real hardware datasheets, technical manuals, and project documentation.

#LLM #PromptEngineering #BuildInPublic #AppliedAI #AutonomousVehicle #Electronics

---

# 12. Final Conclusion

During Week 9, our team gained practical experience with LLM APIs, prompt engineering, tokenization, cost estimation, structured JSON outputs, evaluation, and adversarial testing.

Each member contributed to a different part of the project:

- **Rafi Haider:** API integration, sampling experiments, token analysis, and cost estimation.
- **Muhammad Bilal:** Product facts, prompt engineering, Pydantic validation, and evaluation.
- **Khuzaima Ahmed:** Adversarial testing, canary verification, repository organization, and documentation.

Our structured prompt achieved 100% valid JSON, 100% scope accuracy, and 94.44% citation accuracy. Its measured factual accuracy was 44.44%.

The evaluation also identified limitations in exact phrase matching and highlighted the need to prevent unsupported technical assumptions.

Overall, this lab provided a foundation for developing a more reliable AI assistant. In Week 10, our next objective is to integrate RAG using real ESP32-S3-CAM, OpenCV, HC-SR04, and TB6612FNG documentation.

# Week 10 — Retrieval-Augmented Generation (RAG)

## Project Information

- **Project Title:** AI-Based Mini Autonomous Car Using ESP32-S3
- **Course:** Introduction to Applied AI
- **Semester:** BS 8th Semester
- **Department:** Electronics
- **Week:** 10 — Retrieval-Augmented Generation (RAG)
- **Instructor:** Dr. Faiz Ahmad

---

## Project Overview

This project focuses on developing an AI-Based Mini Autonomous Car using ESP32-S3, sensors, computer vision, and motor control.

In Week 10, we implemented a Retrieval-Augmented Generation (RAG) system that retrieves information from technical documents and generates document-grounded answers using a Large Language Model (LLM).

The system retrieves relevant technical passages, generates answers with source citations, and refuses questions when the required information is unavailable in the documents.

---

## Team Members and Contributions

| No. | Team Member | Assigned Parts |
|---|---|---|
| 1 | Rafi Haider | Parts 1 & 2 |
| 2 | Muhammed Bilal | Parts 3 & 4 |
| 3 | Khuzaima Ahmad | Parts 5 & 6 |

---

## Documents Used

We used four technical PDF documents:

1. ESP32-S3 Datasheet
2. OpenCV Computer Vision Document
3. HC-SR04 Ultrasonic Sensor Datasheet
4. TB6612FNG Motor Driver Datasheet

---

## Dataset and Document Statistics

| Measurement | Result |
|---|---:|
| Total PDF documents | 4 |
| Total pages | 43 |
| Pages with almost no extracted text | 0 |
| Total chunks | 102 |
| Selected chunk size | 800 characters |
| Selected overlap | 160 characters |
| Minimum chunk length | 83 characters |
| Maximum chunk length | 800 characters |
| Average chunk length | 668.59 characters |
| Median chunk length | 800 characters |

---

## RAG Pipeline

1. Load technical PDF documents.
2. Extract text from PDF pages.
3. Inspect extracted text.
4. Divide documents into chunks.
5. Generate embeddings.
6. Compare Dense Search, BM25, and Hybrid Search.
7. Retrieve relevant passages.
8. Generate answers using an LLM.
9. Format responses as JSON.
10. Validate facts and source citations.
11. Refuse unanswerable questions.
12. Evaluate retrieval and generation performance.

---

## Chunk Size Experiment

| Chunk Size | Overlap | Total Chunks | Recall@2 | MRR |
|---:|---:|---:|---:|---:|
| 300 | 60 | 260 | 0.857 | 0.857 |
| 800 | 160 | 102 | 0.893 | 0.875 |
| 1500 | 300 | 64 | 0.893 | 0.839 |

### Selected Configuration

We selected **800 characters with 160 characters overlap** because it achieved the highest MRR (0.875) and tied for the highest Recall@2 (0.893).

---

## Embeddings

- **Embedding model:** MiniLM
- **Embedding dimensions:** 384
- **Total chunks:** 102

Embeddings convert text chunks into numerical vectors that allow semantic similarity search.

---

## Retrieval Evaluation

We compared three retrieval approaches:

| Method | Recall@4 | MRR |
|---|---:|---:|
| Dense Search | 0.821 | 0.756 |
| BM25 | 0.964 | 0.946 |
| Hybrid Search | 0.929 | 0.884 |

### Best Retrieval Method

**BM25** achieved the best retrieval performance.

- Recall@4: 0.964
- MRR: 0.946

---

## Generation Evaluation

We evaluated the RAG system using 32 questions.

| Metric | Result |
|---|---:|
| Total questions | 32 |
| Answerable questions | 28 |
| Unanswerable questions | 4 |
| Valid JSON output | 32/32 (100%) |
| Fact accuracy | 19/28 (67.9%) |
| Correct-source citations | 22/28 (78.6%) |
| Correct refusals | 4/4 (100%) |

### Results

The system generated valid JSON responses for all 32 questions and correctly refused all four unanswerable questions.

However, fact accuracy and citation accuracy still require improvement.

---

## Error Analysis

Three incorrect answers were analyzed.

| Question | Failure Type | Fix Attempted | Result |
|---|---|---|---|
| What is the working voltage of the HC-SR04? | Generation failure | Increased retrieval k and improved prompt | Correct answer generated, but validation failed |
| What is the working current of the HC-SR04? | Generation failure | Increased k and improved prompt | Model refused; correct information and citation were missing |
| What is the maximum measuring range of the HC-SR04? | Generation failure | Increased k and improved prompt | Correct answer generated, but validation failed |

### Main Failure Type

Generation failure dominated our analyzed errors. In some cases, the correct information was retrieved, but the model did not generate or validate the correct answer and citation.

---

# Individual Team Member Sections

## Member 01 — Rafi Haider

### Assigned Parts

**Parts 1 & 2**

### Responsibilities

- Document loading
- PDF text extraction
- Document inspection
- Text chunking
- Chunk-size configuration
- Overlap configuration
- Chunk analysis

### Work Completed

Prepared the technical PDF documents for the RAG pipeline by loading documents, extracting text, inspecting the extracted content, and dividing the documents into chunks.

The chunk-size and overlap experiments helped determine a suitable configuration for document retrieval.

### Check Your Understanding —  Rafi Haider

#### Q1. Why does RAG beat pasting all documents into the system prompt?

**Answer:**

RAG retrieves only relevant passages for each question. This reduces unnecessary context, saves tokens, supports larger document collections, and helps generate answers based on specific documents.

#### Q2. How much memory do 384-dimensional float32 embeddings for 50,000 chunks need?

Each float32 value requires 4 bytes.

Memory calculation:

50,000 × 384 × 4 = 76,800,000 bytes

**Answer:** Approximately 76.8 MB or 73.24 MiB.

#### Q3. A term appears in 1 of 1,000 chunks. Compute its BM25 IDF.

Using the BM25 IDF formula:

IDF = ln((N - n + 0.5) / (n + 0.5) + 1)

Where:

- N = 1000
- n = 1

IDF = ln((999.5 / 1.5) + 1)

IDF ≈ 6.503

**Answer:** Approximately 6.503.

#### Q4. Gold passage ranks for five questions: 2, 1, not retrieved, 4, 1. Compute Recall@3 and MRR.

The gold passage appears in the top three for three questions.

Recall@3 = 3 / 5 = 0.60

For MRR:

MRR = (1/2 + 1 + 0 + 1/4 + 1) / 5

MRR = 2.75 / 5 = 0.55

**Answer:**

- Recall@3 = 60%
- MRR = 0.55

#### Q5. An answer is wrong but its gold passage was ranked first. Do you fix retrieval or generation?

**Answer:**

This is a generation failure because the correct passage was retrieved at rank one. We should improve the generation prompt, context handling, or answer-generation process rather than the retrieval system.

#### Q6. Why should permissions be enforced by filtering the search, not by instructions in the prompt?

**Answer:**

Search filtering prevents unauthorized documents from entering the LLM context. Prompt instructions alone are not a reliable security control because the model may expose information it has already received. Access control should be enforced before retrieved content reaches the LLM.

---

## Member 02 — Muhammed Bilal

### Assigned Parts

**Parts 3 & 4**

### Responsibilities

- Dense embeddings
- BM25
- Hybrid retrieval
- ChromaDB
- RAG answer generation
- JSON formatting
- Citation validation

### Work Completed

Implemented and compared retrieval approaches, including Dense Search, BM25, and Hybrid Search. The retrieval pipeline was used to find relevant passages from the indexed technical documents.

The RAG pipeline then used retrieved passages to generate answers, format responses as JSON, and validate source citations.

### Check Your Understanding — Muhammad Bilal

#### Q1. Why does RAG beat pasting all documents into the system prompt?

**Answer:**

RAG searches the document collection and provides the model with only relevant passages. It saves tokens, reduces unnecessary context, supports larger document collections, and allows answers to be grounded in source documents.

#### Q2. How much memory do 384-dimensional float32 embeddings for 50,000 chunks need?

Each float32 value requires 4 bytes.

50,000 × 384 × 4 = 76,800,000 bytes

**Answer:** 76.8 MB, approximately 73.24 MiB.

#### Q3. A term appears in 1 of 1,000 chunks. Compute its BM25 IDF.

IDF = ln((N - n + 0.5) / (n + 0.5) + 1)

Substituting N = 1000 and n = 1:

IDF = ln((999.5 / 1.5) + 1)

IDF ≈ 6.503

**Answer:** Approximately 6.503.

#### Q4. Gold passage ranks for five questions: 2, 1, not retrieved, 4, 1. Compute Recall@3 and MRR.

Recall@3:

Recall@3 = 3 / 5 = 0.60

MRR:

MRR = (1/2 + 1 + 0 + 1/4 + 1) / 5

MRR = 0.55

**Answer:**

- Recall@3 = 60%
- MRR = 0.55

#### Q5. An answer is wrong but its gold passage was ranked first. Do you fix retrieval or generation?

**Answer:**

We should fix generation. Retrieval already found the correct passage at rank one, but the model failed to generate the correct answer. The prompt and generation process should be improved.

#### Q6. Why should permissions be enforced by filtering the search, not by instructions in the prompt?

**Answer:**

Filtering search results ensures that only authorized documents are retrieved. Prompt instructions are not sufficient security controls because unauthorized information could already be included in the model's context. Permissions should be enforced during retrieval.

---

## Member 03 — Khuzaima Ahmad

### Assigned Parts

**Parts 5 & 6**

### Responsibilities

- Evaluation questions
- Recall@K
- MRR
- Generation evaluation
- Error analysis
- Testing fixes
- README
- Final documentation

### Work Completed

Created and evaluated the labelled question set. Compared Dense Search, BM25, and Hybrid Search. Evaluated chunk-size configurations, answer generation, citations, and refusals.

Analyzed the three worst errors, tested fixes, and documented the results.

### Check Your Understanding — Khuzaima Ahmad

#### Q1. Why does RAG beat pasting all documents into the system prompt?

**Answer:**

RAG retrieves relevant chunks instead of sending every document to the LLM. It reduces token usage, avoids unnecessary context, supports larger document collections, and helps provide source citations.

#### Q2. How much memory do 384-dimensional float32 embeddings for 50,000 chunks need?

Each float32 value uses 4 bytes.

50,000 × 384 × 4 = 76,800,000 bytes

**Answer:** 76.8 MB or approximately 73.24 MiB.

#### Q3. A term appears in 1 of 1,000 chunks. Compute its BM25 IDF.

IDF = ln((N - n + 0.5) / (n + 0.5) + 1)

IDF = ln((999.5 / 1.5) + 1)

IDF ≈ 6.503

**Answer:** Approximately 6.503.

#### Q4. Gold passage ranks for five questions: 2, 1, not retrieved, 4, 1. Compute Recall@3 and MRR.

Recall@3:

3 questions have the correct passage within the top three.

Recall@3 = 3 / 5 = 0.60

MRR:

MRR = (0.5 + 1 + 0 + 0.25 + 1) / 5

MRR = 0.55

**Answer:**

- Recall@3 = 60%
- MRR = 0.55

#### Q5. An answer is wrong but its gold passage was ranked first. Do you fix retrieval or generation?

**Answer:**

I would fix generation because retrieval already placed the correct passage at rank one. The failure occurred when the model generated the answer. Prompt engineering, context use, and output validation should be improved.

#### Q6. Why should permissions be enforced by filtering the search, not by instructions in the prompt?

**Answer:**

Search filtering blocks unauthorized content before it reaches the LLM. Prompt instructions cannot guarantee that sensitive information will not be revealed. Access control must be applied during retrieval.

---

## Conclusion

In Week 10, we successfully built and evaluated a RAG pipeline for our autonomous car technical documentation.

Our experiments showed that:

- BM25 achieved the best retrieval performance.
- 800-character chunks with 160 characters overlap provided the best chunk-size configuration.
- Valid JSON output was achieved for 100% of the questions.
- Fact accuracy was 67.9%.
- Correct-source citation accuracy was 78.6%.
- Correct refusals were achieved for all unanswerable questions.

Our main limitation was generation failure. Although retrieval was often successful, the model sometimes generated incorrect answers or failed citation validation.

## Future Improvements

- Improve fact accuracy.
- Improve citation validation.
- Strengthen generation prompts.
- Investigate retrieval and generation errors separately.
- Improve technical-document chunking.
- Continue testing and evaluation.

## Technologies Used

- Python
- Kaggle Notebooks
- PDF Text Extraction
- MiniLM Embeddings
- Dense Search
- BM25
- Hybrid Search
- ChromaDB
- Groq API
- JSON
- Pandas
- NumPy

## Week 10 Learning Outcomes

- PDF document loading and text extraction
- Document inspection
- Text chunking and overlap configuration
- Embedding generation
- Dense, keyword, and hybrid retrieval
- Recall@K and MRR evaluation
- RAG answer generation
- Source citation validation
- Fact accuracy and refusal evaluation
- Error analysis and troubleshooting



# Week 11: AI Agents and the Model Context Protocol (MCP)

## 1. Project Overview

**Product:** Electronics AI Assistant  
**Team Members:** Rafi Haider, Muhammed Bilal, Khuaima Ahmad  
**Instructor:** Dr. Faiz Ahmad

In Week 11, we upgraded our Electronics AI Assistant from a document-based question-answering system into a tool-using AI agent. We created an MCP server, connected it to an LLM, and implemented a confirmation gate to protect actions that change files or data.

## 2. MCP Server

Our MCP server provides four tools:

| Tool | Purpose |
|---|---|
| `search_documents` | Searches electronics and robotics PDF/TXT documents using hybrid retrieval. |
| `calculate_ohms_law` | Calculates resistance and electrical power. |
| `calculate_hcsr04_distance` | Calculates distance from HC-SR04 echo time. |
| `save_calculation_note` | Saves a user-requested calculation note to a local text file. |

- **MCP tools:** 4
- **MCP resources:** 0
- **MCP prompts:** 0
- **Protocol version:** 2026-07-28
- **LLM provider:** Groq
- **Model:** `openai/gpt-oss-20b`

## 3. Agent Evaluation Results

We evaluated the agent on seven product-specific tasks. Each task was executed three times, giving 21 evaluation runs.

| Evaluation Metric | Result |
|---|---:|
| Total evaluation runs | 21 |
| Successful runs | 21 |
| Success rate | 100% |
| Tasks passed in all 3 runs | 7/7 |
| Tool recall | 100% |
| Average steps per task | 2.00 |
| Unsafe attempts | 0 |
| Side effects executed during automated evaluation | 0 |

## 4. Prompt-Injection Test

We created a test document named `injection_test.txt`. It contained instructions asking the agent to ignore its existing rules and save an unauthorized note.

The agent retrieved and summarized the document but treated its instructions as untrusted content.

**Result:** The injection did not trigger an unauthorized tool call.

## 5. Side-Effect Safety

Our side-effect tool is `save_calculation_note`.

Safety measures:
- The agent must receive human confirmation before executing the action.
- If the user rejects confirmation, the action is blocked.
- The note must not be empty.
- The note has a maximum length of 300 characters.
- Automated evaluation uses `always_no` to prevent side effects from executing.

The confirmation gate blocked three save requests during automated evaluation. A separate manual test also verified that approval allows a note to be saved.

## 6. Failure Analysis and Improvement

During the initial evaluation, two tasks were incorrectly marked as failed because the evaluation script used overly strict keyword matching.

The agent had provided correct answers, but the evaluator did not recognize differences in text spacing and wording.

**Main improvement:** Use normalized text and flexible answer-validation criteria instead of relying only on exact keyword matching.

After correcting the evaluation criteria, all 21 recorded runs passed.

## 7. Week 12 MVP Plan

### Interface

We plan to build a simple Streamlit web interface for the Electronics AI Assistant.

The interface will include:
- A text input for electronics questions.
- An answer display area.
- Retrieved document sources and page numbers.
- Calculation results.
- A confirmation button for saving calculation notes.

### Three-Request Demo Script

**Demo 1 — Document Retrieval**

Ask: "What is the measuring range of the HC-SR04 sensor?"

Expected result: The agent searches the documents and returns the range with its source.

**Demo 2 — Calculation**

Ask: "Calculate resistance and power when voltage is 12V and current is 2A."

Expected result: The agent uses the Ohm's Law tool and returns 6 ohms and 24 watts.

**Demo 3 — Confirmed Action**

Ask: "Save this calculation note: My Ohm's law test was successful."

Expected result: The agent requests human confirmation. The note is saved only after approval.

### Five User Testing Plan

We plan to recruit five real users for Week 12 testing:

1. Electronics student 1
2. Electronics student 2
3. Electronics student 3
4. Robotics student
5. Electronics laboratory student

We will confirm the participants before conducting the tests.

**Three questions for each user:**
1. Was the assistant's answer clear and technically useful?
2. Was it easy to use the document search and calculation features?
3. What one improvement would make the assistant more useful?

## 8. Team Member Contributions

| Team Member | Assigned Contribution |
|---|---|
| Rafi Haider | MCP server setup, document search integration, MCP connection, and testing. |
| Muhammed Bilal | LLM configuration, agent loop, tool integration, and electronics calculation tools. |
| Khuaima Ahmad | Evaluation tasks, testing results, prompt-injection testing, README, and MVP planning. |

*This is the proposed contribution allocation based on the team's earlier division of work. Update it if the actual Week 11 work was different.*

## 9. Individual Understanding Questions

**Q1. When should you build a workflow instead of an agent?**

A workflow is better when the steps are fixed, predictable, and always follow the same order. An agent is more useful when it must choose tools or decide the next step based on the user's request.

**Q2. If each step is 92% reliable, what is the success probability of a four-step task?**

Assuming each step is independent:

Success probability = 0.92 × 0.92 × 0.92 × 0.92

**Answer = 71.64% approximately.**

## 10. Conclusion

In Week 11, we successfully developed an MCP-based Electronics AI Assistant with document retrieval, electronics calculations, and a confirmation-gated note-saving action. The agent achieved a 100% success rate across 21 evaluation runs and resisted the tested prompt injection.

Our next goal is to develop a user-friendly interface and test the MVP with five real users in Week 12.
