---

# **How the Code Works 🧠⚙️**

This page explains how the Random Walk Price Simulator is structured and how each part of the code works together. The project is intentionally simple, modular, and easy to extend — perfect for learning or building more advanced models later.

---

## **1. Overview of the Architecture**

The project follows a clean, minimal structure:

```
src/
    random_walk.py      → Core simulation logic
    plot_utils.py       → Plotting utilities
    main.py             → Entry point to run everything
```

Each file has a single responsibility:

- **`random_walk.py`** generates returns and converts them into prices  
- **`plot_utils.py`** handles all visualizations  
- **`main.py`** orchestrates the simulation and plotting  

This separation keeps the code readable and easy to expand.

---

## **2. `random_walk.py` — The Simulation Engine**

This file contains the `RandomWalkSimulator` class, which performs three main tasks:

### **a) Generate random returns**
Returns are drawn from a normal distribution:

- mean = `mu`  
- volatility = `sigma`  
- number of steps = `steps`  

The method:

```
simulate_returns()
```

produces a NumPy array of i.i.d. random returns.

---

### **b) Convert returns → prices**
Prices evolve through geometric compounding:

```
S_t = S_0 × exp(cumulative sum of returns)
```

The method:

```
returns_to_prices()
```

takes the return series and produces a price path.

---

### **c) Full pipeline**
The method:

```
simulate_path()
```

runs both steps and returns:

- the full price path  
- the underlying return series  

This is the core of the entire project.

---

## **3. `plot_utils.py` — Visualization Tools**

This file contains two plotting functions:

### **a) `plot_price_path()`**
Creates a line plot of the simulated price path.

- x‑axis: time steps  
- y‑axis: price  
- shows how randomness accumulates over time  

---

### **b) `plot_return_distribution()`**
Creates a histogram + KDE curve of the returns.

This helps visualize:

- the distribution shape  
- whether returns look Gaussian  
- how volatility affects spread  

Both functions use Matplotlib and Seaborn for clean, readable plots.

---

## **4. `main.py` — Running the Simulation**

This is the entry point of the project.

It performs three steps:

### **1. Create the simulator**
```
model = RandomWalkSimulator(mu, sigma, seed)
```

### **2. Generate prices and returns**
```
prices, returns = model.simulate_path()
```

### **3. Plot the results**
```
plot_price_path(prices)
plot_return_distribution(returns)
```

Running:

```
python src/main.py
```

will automatically generate both plots.

---

## **5. How Everything Fits Together**

Here’s the flow:

```
main.py
   ↓
RandomWalkSimulator (random_walk.py)
   ↓
simulate_returns()
   ↓
returns_to_prices()
   ↓
price path + returns
   ↓
plot_utils.py
   ↓
visualizations
```

This modular design makes it easy to:

- swap in new return models  
- add new plotting functions  
- extend the simulation logic  
- build more advanced stochastic models  

---

## **6. Extending the Code**

Because the architecture is modular, you can easily add:

- Student‑t noise  
- drift regimes  
- volatility scaling  
- multi‑asset random walks  
- GBM or OU models  
- calibration tools  
