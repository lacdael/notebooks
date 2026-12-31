# Python Notebooks Collection

This repository contains a set of **interactive Python notebooks** exploring various computer science concepts, algorithms, and applications. Each notebook is designed as a self-contained playground for experimentation and learning.

Before running the notebooks, ensure that all dependencies are installed in the same virtual environment:

```bash
env/bin/python3 -m pip install <library>
```

## Notebooks Overview

### 1. Merkle Trees

A playground for **Merkle Trees**, featuring ASCII visualizations using a `crc8` function for hashing.
Merkle Trees allow efficient grouping of hashes and provide a **proof of membership** for data integrity verification.

---

### 2. Digital Signal Processing (DSP)

Implements an **IIR digital signal processing class** along with:

* A **steady-state detection (SSD)** function
* A **peak detection** function
* Animated visualizations using `matplotlib`

Useful for experimenting with signals and understanding real-time signal analysis.

---

### 3. PID Controller

An implementation of a **PID (Proportional–Integral–Derivative) controller**, including:

* Graphical visualizations of the PID in operation
* Step-by-step feedback control simulations

PID controllers are widely used to maintain a system output at a **target value** using feedback loops.

---

### 4. Markov Chains

Explore **Markov Chains** to predict the next state of a system based on the **current state** and learned patterns.
Includes example implementations and experiments with state transitions.

---

### 5. Q-Learning

A hands-on introduction to **reinforcement learning** using **Q-learning**, demonstrated with a **MACD trading strategy** example.
Learn how an agent can optimize decisions over time based on **reward signals**.

### 6. ADSR Envelope

A look a implementing an envelope from first principles, and how to apply it in an embedded environment. 


---

### 7. [Digital Reverb](Reverb.ipynb)

A look at implimenting a reverb effect, suitable for an embedded environment. 

---

### Additional Resources

* `libs/` – Contains helper libraries, including indicator functions for trading strategies.
* `assets/` – Example data files, audio samples, and CSVs used in the notebooks.

---

### Notes

* Some notebooks rely on **external data files** in the `assets/` folder. Make sure the paths are correct.
* Designed for Python 3.11+

