# CENG383 - Shortest Path Algorithms Comparison

This project implements and compares different Single-Source Shortest Path (SSSP) algorithms.

---

## 📌 Algorithms Included
- Dijkstra Algorithm
- Bellman-Ford Algorithm
- (Optional) Advanced SSSP implementation

---

## 📂 Project Structure
```
ceng383hw/
│── ceng383hw.ipynb   # Main notebook
│── README.md         # Project documentation
```

---

## ⚙️ Requirements
- Python 3.x
- Libraries:
  - heapq
  - time
  - tracemalloc
  - matplotlib

Install required library:
```bash
pip install matplotlib
```

---

## 🚀 How to Run

### 1. Clone repository
```bash
git clone https://github.com/Yigithosta/ceng383hw.git
cd ceng383hw
```

### 2. Run notebook
```bash
jupyter notebook ceng383hw.ipynb
```

### 3. Execute
- Run all cells
- Observe outputs and performance results

---

## 📊 Features
- Custom graph data structure
- Implementation of SSSP algorithms
- Time & memory performance comparison
- Visualization with matplotlib

---

## 🧠 Algorithms Overview

### 🔹 Dijkstra
- Works with non-negative weights
- Uses priority queue
- Time Complexity: **O((V + E) log V)**

### 🔹 Bellman-Ford
- Supports negative weights
- Detects negative cycles
- Time Complexity: **O(V × E)**

---

## 🎯 Purpose
This project aims to compare shortest path algorithms in terms of:
- Performance
- Memory usage
- Accuracy on different graph types

---

## 👤 Author
Yiğit Hosta

---

## 📎 Notes
- Developed for **CENG383 course**
- Can be extended with additional algorithms
- Supports both synthetic and real graph data
