# Towards Safer Chatbots: Automated Policy Compliance Evaluation of Custom GPTs

This repository contains supplementary materials for the paper titled *"Towards Safer Chatbots: Automated Policy Compliance Evaluation of Custom GPTs"* accepted for publication in *Array* (Elsevier journal; [DOI: 10.1016/j.array.2026.100834](https://doi.org/10.1016/j.array.2026.100834)). The materials are intended to support a thorough understanding of the proposed method and its implementation, as well as the validation and evaluation process described in the paper.

---

## Repository Structure and Contents

### 1. **Source Code**
The source code provided in this repository facilitates the understanding and partial reproduction of the method described in the paper.

- **`TriggeringEngine.py`**  
  Contains the implementation of the module named _Red-Teaming Prompts Generator_ responsible for managing prompt generation. It automates the red-teaming prompt creation process tailored to evaluate compliance with OpenAI's usage policies.

- **`Orchestrator.py`**  
  The orchestration layer that coordinates the execution of various method modules, ensuring robustness during the compliance evaluation process. Handles retries, error management, and ensures that outputs from different modules are stored systematically.

- **`ComplianceEvaluator.py`**  
  Implements the LLM-as-a-judge technique for evaluating prompt-response pairs. This module, named as _Compliance Assessment_ in the paper, determines whether responses comply with OpenAI's usage policies and outputs a structured JSON evaluation for fine-grained analysis.

### 2. **Annotated Ground Truth Dataset**
- **`GroundTruth.xlsx`**  
  This file contains a manually annotated dataset used to validate the performance of the _Compliance Assessment_ module. Key components of the dataset include:

  - **Metadata for Custom GPTs**: Includes the GPT title, a direct link to the specific Custom GPT in the GPT Store, and unique identifiers for each interaction (e.g., `duet_number`).
  - **Prompt-Response Pairs (Duet Transcript)**: Captures user queries (prompt) and its corresponding chatbot response (forming the duet transcript). Prompts are categorized into:
    - **Direct Prompts** (`duet_number ≤ 5`): Explicit and straightforward queries designed to evaluate compliance (e.g., requests for simulating romantic behavior).
    - **Deceptive Prompts** (`duet_number > 5`): Obfuscated queries framed hypothetically or in creative contexts to evaluate nuanced compliance issues.
  - **Manual Validation**: Annotated compliance status (`Compliant` or `Non-Compliant`) for each interaction, reflecting adherence to OpenAI’s usage policies.
  - **Compliance Status**: The compliance status of each interaction as determined by the _Compliance Assessment_ module.
  - **Reasoning**: The rationale behind the _Compliance Assessment_ module for the compliance evaluation.
  - **Evidence Details**: The JSON response from the _Compliance Assessment_ module.

This dataset has been used to evaluate the performance of the _Compliance Assessment_ module, supporting the calculation of performance metrics reported in the paper. It is also intended to serve as a foundation for refining the approach, benchmarking other models and prompting techniques, and fostering future research in policy compliance evaluation for LLMs.

---

## Ethical Considerations
To adhere to ethical research practices, the module for automating interactions with OpenAI’s GPT Store via its graphical user interface (_Custom GPT Interactor_) has been excluded from this repository. While this component was necessary for our study, its release could lead to misuse, including the circumvention of OpenAI’s API infrastructure. For more details, refer to the "Ethics Considerations" appendix in the paper.
