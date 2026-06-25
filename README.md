# Prompt Engineering & Context Injection Simulator

A lightweight Streamlit application that demonstrates the mechanics of **Prompt Engineering**, **Context Injection**, and **JSON Output Enforcement** entirely in the frontend—without requiring any active LLM API keys or incurring token costs.

This project is ideal for educational purposes, workshops, or quick demonstrations of how AI orchestration frameworks (like LangChain or Semantic Kernel) structure data before sending it to a Large Language Model.

---

## 🚀 Features

* **Context Injection:** Converts a local CSV dataset into structured JSON records and injects it seamlessly into a system prompt.
* **Dynamic Prompt Generation:** View the exact raw prompt format (including System Roles, User Input, and Schema instructions) in real-time.
* **Deterministic Output Matching:** Simulates AI responses using a pattern-matching function to guarantee strict JSON formatting based on the requested question.
* **Interactive UI:** Built using Streamlit for an easy-to-use, responsive web interface.

---

## 📁 Repository Structure

```text
├── app.py          # The core Streamlit application script
├── employees.csv   # Sample dataset containing employee HR records
└── README.md       # Project documentation
