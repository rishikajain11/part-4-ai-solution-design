Dataset Source: https://drive.google.com/drive/folders/1QnXVOGNOP6o9tx_nJpTsVqd0irSLx789?usp=drive_link

# Part 4: AI Solution Design for a Business Problem

## Project Overview

This repository contains an AI solution design for a manufacturing quality-control problem.

The proposed solution is a **CNN-based visual defect inspection system** that classifies product images into defect categories such as normal, scratch, dent, and stain. The report explains the business problem, AI task type, data requirements, model recommendation, evaluation plan, responsible AI risks, and final solution summary.

## Selected Domain

**Manufacturing**

## Selected AI Task Type

**Image Classification**

## Recommended Model

**Convolutional Neural Network (CNN)**

A CNN is recommended because the problem uses image data and requires the model to learn visual patterns such as surface marks, scratches, dents, and stains.

## Repository Structure

```text
part-4-ai-solution-design/
├── README.md
├── solution_report.md
└── diagrams/
    └── solution_architecture.png
```

## Files

- `solution_report.md`: Full solution report covering Tasks 1 to 8.
- `diagrams/solution_architecture.png`: Visual architecture of the proposed AI system.

## How to Review

1. Open `solution_report.md`.
2. Read the report task by task.
3. Open `diagrams/solution_architecture.png` to view the proposed AI workflow.

## Summary

The solution is designed to support manufacturing quality control by using product images and a CNN classifier to detect visual defects. Human review is included for low-confidence predictions to reduce business risk and support responsible AI deployment.
