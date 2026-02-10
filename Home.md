Here’s a corrected, complete **Wiki homepage** in pure Markdown, with a proper link to the **Mathematical Foundations** page.

You can name this page `Home` in the Wiki, and the math page `Mathematical Foundations of the Random Walk Simulation`.

---

# **Welcome to the Random Walk Price Simulator Wiki 📈🎲**

This Wiki provides an overview of the ideas behind the **Random Walk Price Simulator**. The goal is to show how simple, random returns can generate realistic‑looking price paths — a core concept in quantitative finance.

Use this Wiki to explore the math, intuition, implementation details, and possible extensions of the project.

---

## **📘 Contents**

### **1. Mathematical Foundations**  
A beginner‑friendly explanation of how random returns translate into price dynamics, including:

- what a random walk is  
- how returns are modeled  
- how returns are converted into prices  
- why log returns are convenient  

👉 Read it here: **[[Mathematical Foundations of the Random Walk Simulation]]**

---

### **2. How the Code Works**  
A walkthrough of the project structure and logic, including:

- how returns are generated  
- how returns are converted to prices  
- how plots are produced  
- how `main.py` orchestrates everything  

👉 Suggested page name: `How the Code Works`  
*(You can create this page later and link it as: `[[How the Code Works]]`.)*

---

### **3. Visual Examples**  
A gallery‑style page showing:

- example price paths  
- example return distributions  
- short commentary on what each plot illustrates  

👉 Suggested page name: `Visual Examples`  
*(You can create this page and link it as: `[[Visual Examples]]`.)*

---

### **4. Extensions and Future Work**

Ideas for extending the project, such as:

- alternative return distributions (e.g., Student‑t)  
- time‑varying volatility  
- drift regimes  
- comparison with Geometric Brownian Motion (GBM)  
- multi‑asset random walks  

👉 Suggested page name: `Extensions and Future Work`  
*(You can create this page and link it as: `[[Extensions and Future Work]]`.)*

---

## **🎯 Purpose of This Project**

This project is meant to be:

- a **lightweight introduction** to random walks in finance  
- a **clean, minimal codebase** for simulating return‑driven price paths  
- a **visual tool** for building intuition about randomness and compounding  
- a **foundation** for more advanced stochastic models

It’s suitable for learning, experimentation, interview preparation, and portfolio building.

---

## **🚀 Getting Started**

To run the simulation locally:

```bash
pip install -r requirements.txt
python src/main.py
```

This will generate:

- a **price path plot**  
- a **return distribution plot**  

Both are based on a simple random walk on returns.

---

## **📚 Recommended Reading Order**

1. **[[Mathematical Foundations of the Random Walk Simulation]]**  
2. *(Optional)* `[[How the Code Works]]`  
3. *(Optional)* `[[Visual Examples]]`  
4. *(Optional)* `[[Extensions and Future Work]]`  

---
