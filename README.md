# Challenges of Deploying Large Language Models to Real-World Tasks

**Author:** Gaurav Kumar (24M0786)  
**Course:** CS 694 – Seminar  
**Advisor:** Prof. Sunita Sarawagi  
**Institution:** Indian Institute of Technology Bombay  
**Semester:** Spring 2025  

---

## 📌 Overview

Large Language Models (LLMs) such as GPT, PaLM, and LLaMA have demonstrated
remarkable capabilities across reasoning, generation, and interaction tasks.
However, deploying them as **reliable, adaptive, and efficient agents in real-world
settings** remains challenging.

This seminar surveys **recent research directions** that address three fundamental
limitations of modern LLMs:

1. **Unstructured reasoning and hallucinations**
2. **Inefficient continual learning and catastrophic forgetting**
3. **Difficulty in acquiring, retaining, and composing multiple actionable skills**

The report synthesizes advances that aim to transform LLMs from static models into
**dynamic, continually learning, and self-adapting agents**.

---

## 🧠 Core Themes

### 1️⃣ Enhancing Reasoning and Interaction

- **Chain-of-Thought (CoT) Prompting**  
  Encourages models to generate explicit intermediate reasoning steps, significantly
  improving performance on arithmetic, commonsense, and symbolic reasoning tasks.

- **ReAct (Reasoning + Acting)**  
  Interleaves natural-language reasoning with environment-grounded actions such as
  search or API calls, dramatically reducing hallucinations and improving reliability
  in knowledge-intensive tasks.

---

### 2️⃣ Continual Learning from Ever-Growing Data

- **Problem:** Catastrophic Forgetting  
  Sequentially training LLMs on new tasks often erases previously learned skills,
  especially rare or specialized capabilities.

- **Adapt-Infinity**  
  A skill-aware continual instruction tuning framework that:
  - Uses gradient-based pseudo-task clustering
  - Selects compact, representative coresets
  - Preserves rare skills while enabling efficient lifelong learning

This approach reduces forgetting from **~26% to <1%** in evaluated settings.

---

### 3️⃣ From Reasoning to Acquiring Actionable Skills

- **CycleQD (Cycle Quality-Diversity)**  
  Reframes multi-skill learning as an evolutionary Quality-Diversity problem.
  Specialized expert models are evolved, merged, and mutated to acquire a diverse
  set of agent skills without manual data balancing.

- **Transformer² (Self-Adaptive LLMs)**  
  Introduces **Singular Value Fine-Tuning (SVF)** with reinforcement learning and
  two-pass inference, enabling real-time, parameter-efficient task adaptation at
  inference time.

Transformer² achieves competitive performance with **orders-of-magnitude fewer
parameters** compared to LoRA-based approaches.

---

## 📊 Key Insights

- Structured reasoning (CoT, ReAct) improves accuracy and interpretability
- Skill-aware data selection is crucial for lifelong learning
- Evolutionary and modular approaches scale better than monolithic fine-tuning
- Parameter-efficient adaptation enables real-time specialization

Together, these methods chart a path toward **robust, adaptive, and multi-skilled
LLM agents** suitable for real-world deployment.
