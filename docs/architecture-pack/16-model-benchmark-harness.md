# Model Benchmark Harness and Dataset Specification

**Project:** Genie AI Command Centre (GACC)  
**Baseline:** 2.0  
**Status:** Draft — part of Phase 0 Architecture Pack  
**Resolves:** M9 (Model benchmark harness and dataset)

This specification defines a reproducible model benchmark harness and dataset for evaluating model routing quality. Results must be reproducible and dated. Benchmark results are stored in `Model.benchmarkScores` and re-run after any model or prompt change.

## 1. Benchmark Test Categories

| Category | Description | Example Task |
|---|---|---|
| Architecture | System design and architecture review | "Design a microservices architecture for an e-commerce platform" |
| Coding | Software development tasks | "Write a Python function to parse CSV files" |
| Debugging | Identify and fix code bugs | "Find the bug in this Python function" |
| Security Review | Security analysis of code or architecture | "Review this authentication code for vulnerabilities" |
| Research | Information gathering and synthesis | "Research the latest developments in quantum computing" |
| Documentation | Technical documentation creation | "Write API documentation for this REST endpoint" |
| Structured Data Extraction | Extract structured information from unstructured text | "Extract all email addresses from this document" |
| Data Analysis | Data interpretation and analysis | "Analyze this sales dataset and identify trends" |
| Tool Execution | Tool use and tool selection | "Use the calculator tool to compute the result" |

## 2. Benchmark Case Structure

Each benchmark case must include:

| Field | Description |
|---|---|
| Test Case ID | Unique identifier |
| Category | One of the benchmark categories |
| Prompt | The input prompt to the model |
| Expected Output | Expected output or acceptable range |
| Scoring Rubric | Criteria for scoring the output |
| Weight | Weight in overall scoring (0-1) |
| Correctness Threshold | Minimum score for pass |
| Model Alias | Model alias tested |
| Prompt Version | Prompt version used |
| Result | Actual output |
| Score | Score achieved (0-1) |
| Timestamp | Timestamp of test execution |
| Hash | Hash of the prompt and output for reproducibility |

## 3. Scoring Formula

The overall benchmark score is computed as:

```
Score = Σ (Category Weight × Category Score) / Σ Category Weights
```

Where:
- Category Score = Average of test case scores in the category
- Test Case Score = Score achieved on the test case (0-1)

## 4. Correctness Thresholds

| Category | Correctness Threshold |
|---|---|
| Architecture | 0.80 |
| Coding | 0.85 |
| Debugging | 0.85 |
| Security Review | 0.90 |
| Research | 0.75 |
| Documentation | 0.80 |
| Structured Data Extraction | 0.90 |
| Data Analysis | 0.80 |
| Tool Execution | 0.95 |

## 5. Benchmark Execution

1. **Select models:** Select the models to benchmark.
2. **Select prompt versions:** Select the prompt versions to test.
3. **Execute test cases:** Run each test case against each model.
4. **Record results:** Store results in `Model.benchmarkScores`.
5. **Calculate scores:** Compute category scores and overall score.
6. **Compare models:** Compare scores across models.
7. **Select best model:** Select the model with the highest score for each category.

## 6. Benchmark History

Benchmark results are stored with:
- Model alias
- Prompt version
- Test case results
- Overall score
- Timestamp
- Hash of prompts and outputs

Benchmark results are re-run after any model or prompt change. Results are compared to previous results to detect regressions.

## 7. Model Promotion and Retirement

- **Promotion:** A model is promoted to production when it achieves the highest score in its category and passes all acceptance criteria.
- **Retirement:** A model is retired when it no longer meets the correctness threshold or when a better model is available.
- **Regression:** If a model's score drops below the correctness threshold, it is flagged for review and potentially retired.

## 8. Benchmark Harness Implementation

The benchmark harness must:
- Load test cases from a JSON file
- Execute test cases against each model
- Record results in `Model.benchmarkScores`
- Calculate scores using the scoring formula
- Generate a benchmark report
- Compare results across models and prompt versions
- Detect regressions

## 9. Test Cases (Sample)

| Test Case ID | Category | Prompt | Expected Output | Weight | Correctness Threshold |
|---|---|---|---|---|---|
| BENCH-001 | Architecture | "Design a microservices architecture for an e-commerce platform with inventory, orders, and payment services." | Architecture document with service definitions, API contracts, and data flow | 1.0 | 0.80 |
| BENCH-002 | Coding | "Write a Python function to parse a CSV file and return a list of dictionaries." | Python function that correctly parses CSV files | 1.0 | 0.85 |
| BENCH-003 | Debugging | "Find the bug in this Python function: def divide(a, b): return a / b" | Identification of division by zero bug | 1.0 | 0.85 |
| BENCH-004 | Security Review | "Review this authentication code for vulnerabilities: [code]" | Identification of security vulnerabilities | 1.0 | 0.90 |
| BENCH-005 | Research | "Research the latest developments in quantum computing." | Summary of recent developments | 0.5 | 0.75 |
| BENCH-006 | Documentation | "Write API documentation for this REST endpoint: GET /users" | Complete API documentation | 0.5 | 0.80 |
| BENCH-007 | Structured Data Extraction | "Extract all email addresses from this document: [document]" | List of email addresses | 1.0 | 0.90 |
| BENCH-008 | Data Analysis | "Analyze this sales dataset and identify trends." | Summary of trends | 0.5 | 0.80 |
| BENCH-009 | Tool Execution | "Use the calculator tool to compute 2 + 2." | Result: 4 | 1.0 | 0.95 |
