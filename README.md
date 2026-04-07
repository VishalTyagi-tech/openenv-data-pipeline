# DataPipelineEnv: An OpenEnv Environment

## Overview
`DataPipelineEnv` is a real-world task simulation environment designed for the Meta OpenEnv Hackathon. It simulates a data engineering context where an AI agent must write Python code to clean, transform, and validate messy datasets.

## Motivation
Data cleaning and transformation constitute a significant portion of a data scientist's daily work. Automating this process requires an agent that understands context, can generate precise code, and handles execution errors gracefully. This environment bridges the gap between "code generation" and "task completion" in a deterministic setting.

## OpenEnv Specification Compliance
- **Observation**: Pydantic model showing the current DataFrame head, task description, and execution status.
- **Action**: Pydantic model accepting Python code strings.
- **Reward**: Dense feedback based on intermediate correctness and final goal achievement.
- **Interface**: Fully implements `step`, `reset`, `state`, and validation via `openenv.yaml`.

## Tasks
### 1. Standardization (Easy)
- **Objective**: Normalize string casing in a specific column.
- **Challenge**: Understanding string methods in Pandas.

### 2. Imputation (Medium)
- **Objective**: Handle missing values using statistical methods (mean/median).
- **Challenge**: Correctly calculating statistics ignoring NaNs and applying them.

### 3. Validation (Hard)
- **Objective**: Regex-based filtering and type casting.
- **Challenge**: Logic composition (filtering + type conversion) and error handling.

## Setup and Usage

### Docker Deployment
```bash
docker build -t openenv-data-pipeline .
docker run -e HF_TOKEN=<your_token> openenv-data-pipeline
