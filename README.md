# Privacy-Utility Trade-off Analysis for Code Completion

This project measures and visualizes the privacy-utility trade-off for code completion using the OpenAI HumanEval dataset.

## Overview

The analysis evaluates how different levels of code obfuscation affect both:
- **Privacy**: Measured using normalized Levenshtein distance between original and obfuscated prompts
- **Utility**: Measured using ROUGE-L F1 score comparing generated completions to canonical solutions

## Setup

1. Install required packages:
```bash
pip install -r requirements.txt
```

2. Open the Jupyter notebook:
```bash
jupyter notebook privacy_utility_tradeoff.ipynb
```

## Methodology

1. Load first 20 examples from OpenAI HumanEval test split
2. Apply two obfuscation levels:
   - **Low obfuscation**: Rename variables with random names
   - **High obfuscation**: Replace names with placeholders (var1, func1, etc.) and remove comments
3. Generate 60 completions using Salesforce/codet5-small model:
   - 20 for original prompts
   - 20 for low-obfuscated prompts
   - 20 for high-obfuscated prompts
4. Calculate scores for each completion
5. Visualize results with scatter plot

## Results

The notebook generates:
- A scatter plot showing Privacy Score vs Utility Score
- Statistical summaries for each obfuscation level
- Correlation analysis
- CSV export of all results

## Files

- `privacy_utility_tradeoff.ipynb`: Main Jupyter notebook with analysis
- `requirements.txt`: Python package dependencies
- `privacy_utility_results.csv`: Generated results (created after running the notebook)

