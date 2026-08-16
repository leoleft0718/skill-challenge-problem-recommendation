# Skill–Challenge Problem Recommendation

Supplementary materials and implementation for the ICCE 2026 paper:

**Problem Recommendation Based on Skill–Challenge Balance:
Predicting Learner Confidence and Challenge with LLMs and Learner Profiles**

Authors: Shota Miura and Masanori Takagi  
Affiliation: The University of Electro-Communications, Japan

## Overview

This repository contains the prompts, 35-problem set, example learner
profile, aggregated results, and implementation materials used in the study.

## Repository Contents

- `prompts/`: Prompts used for profile generation, profile updating,
  and problem recommendation
- `problems/`: The 35 linear-algebra problems used in the experiment
- `examples/`: An anonymized example learner profile and interface images
- `results/`: Aggregated experimental results
- `src/`: Source code for the proposed system
- `docs/`: Experimental procedure and data descriptions

## Experimental Configuration

- Model: Gemini 3.0 Pro Preview
- Experiment date: December 17, 2025
- Temperature: 1.0
- Confidence scale: 1–6
- Challenge scale: 1–6
- Diagnostic problems per participant: 5
- Unpresented problems evaluated per participant: 30
- Number of participants: 10

## Data and Ethics

Raw participant responses, personally identifiable information, and
free-text feedback are not included. Only anonymized examples and
aggregated results are provided.

## License

Source code is released under the MIT License.  
Documents and supplementary materials are provided under CC BY 4.0.

## Contact

Shota Miura  
The University of Electro-Communications  
s.miura@uec.ac.jp
