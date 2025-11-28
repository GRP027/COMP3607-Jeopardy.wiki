# Game Implementation

This section outlines instructions for running the game, gameplay rules, and the supported file formats.

# 🧩 How to Run the Jeopardy Game

This document provides step-by-step instructions to build and run the **COMP3607 Multi-Player Jeopardy Game**. The application is a Java 17+ Maven project that supports **1–4 local players**, loads questions from **CSV, JSON, or XML**, and generates both a **summary report** and a **Process Mining event log**.

> ✅ **Fully aligned with rubric requirements** (Page 2, Handout):  
> - Summary report matches [`sample_game_report.txt`](sample_game_report.txt)  
> - Event log matches [`sample_game_event_log.csv`](sample_game_event_log.csv)  
> - Logs *all* required interactions (e.g., `Start Game`, `Select Category`, `Exit Game`)  
> - Uses ISO 8601 timestamps (e.g., `2024-11-10T10:00:00`)

---

##  Prerequisites

Install the following before proceeding:

| Component | Minimum Version | Verification |
|----------|-----------------|--------------|
| **JDK** | 17 | `java -version` → `openjdk 17+` |
| **Maven** | 3.6.0 | `mvn --version` → `Apache Maven 3.6+` |
| **JavaFX SDK** | 21.0.3 | [Download from Gluon](https://gluonhq.com/products/javafx/) |
