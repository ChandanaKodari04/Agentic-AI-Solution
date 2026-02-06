# Agentic AI – Autonomous Task-Oriented AI Agent

##  Problem Statement
Design an Agentic AI system that can autonomously plan and execute a multi-step task using external tools.  

**User Goal:**  
*“Find the top 3 recent AI research papers on agriculture, summarize them, and store the output in a structured format.”*


##  Architecture Diagram

+-------------------+
|   User Goal Input |
+-------------------+
          |
          v
+-------------------+
|   Task Planner    |  --> Breaks down goal into steps
+-------------------+
          |
          v
+-------------------+       +-------------------+
|   Tool Executor   | ----> |   External Tools  |
| (Search, Summar.) |       | (Web, LLM, DB)   |
+-------------------+       +-------------------+
          |
          v
+-------------------+
| Memory & Context  |  --> Tracks progress, avoids duplication
+-------------------+
          |
          v
+-------------------+
| Structured Output |
|   (JSON / CSV)    |
+-------------------+



## Agent Flow Explanation

1. **Receive Goal**  
   - Input: `"Find the top 3 recent AI research papers on agriculture, summarize them, and store the output in a structured format."`

2. **Task Decomposition**  
   - Step 1: Search for recent AI research papers in agriculture.  
   - Step 2: Select top 3 based on relevance & recency.  
   - Step 3: Summarize each paper (abstract + key contributions).  
   - Step 4: Store results in structured format (JSON/CSV).  

3. **Tool Usage**  
   - **Search Tool:** Queries academic databases (Google Scholar, arXiv).  
   - **Summarization Tool:** Uses LLM to condense abstracts.  
   - **Storage Tool:** Saves structured output (JSON/CSV).  

4. **Memory/Context Handling**  
   - Tracks retrieved papers to avoid duplication.  
   - Maintains context of user goal across steps.  
   - Ensures summaries remain consistent.  

5. **Output Generation**  
   - Produces structured JSON/CSV with fields:  
     - Title  
     - Authors  
     - Year  
     - Summary  



## Sample Output (JSON)

[
  {
    "title": "AI-driven Crop Yield Prediction using Deep Learning",
    "authors": ["A. Sharma", "R. Gupta"],
    "year": 2025,
    "summary": "Proposes a deep learning model integrating satellite imagery and soil data to predict crop yields with higher accuracy."
  },
  {
    "title": "Reinforcement Learning for Smart Irrigation Systems",
    "authors": ["L. Chen", "M. Kumar"],
    "year": 2024,
    "summary": "Applies reinforcement learning to optimize irrigation schedules, reducing water usage while maintaining crop health."
  },
  {
    "title": "Generative AI for Agricultural Disease Detection",
    "authors": ["S. Patel", "Y. Wang"],
    "year": 2025,
    "summary": "Leverages generative AI models to detect plant diseases from leaf images, achieving state-of-the-art accuracy."
  }
]


## Evaluation Focus
- **Reasoning & Planning Logic:** Clear decomposition into search → summarize → store.  
- **Agent Orchestration:** Workflow ensures autonomous execution with minimal human intervention.  
- **Clarity & Explainability:** Modular design with diagram, explanation, and sample output.  




