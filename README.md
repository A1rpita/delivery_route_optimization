

---

## 🧠 Problem Statement
E-commerce platforms like Amazon and Flipkart face the challenge of optimizing delivery routes to minimize **distance, time, and cost**, while considering delivery time windows, parcel values, and vehicle capacity.

This capstone integrates multiple **algorithmic paradigms** — **Recurrence, Greedy, Dynamic Programming (DP), Graph algorithms, and the Traveling Salesman Problem (TSP)** — to design an efficient route optimization model.

---

## 🎯 Objectives
- Model the delivery optimization as a combination of algorithmic paradigms  
- Implement:
  - Recurrence-based route cost estimation  
  - Greedy & DP for parcel selection and time-window constraints  
  - Graph algorithms (Dijkstra & Prim) for route building  
  - TSP (Brute Force / Held-Karp DP) for optimal route finding  
- Analyze computational trade-offs and visualize the delivery route  

---

## ⚙️ Technologies Used
- **Language:** Python  
- **Libraries:** `itertools`, `heapq`, `networkx`, `matplotlib`, `memory_profiler`, `time`  
- **Platform:** Jupyter Notebook / Python Script  

---

## 📥 Input Model
```python
locations = ['Warehouse', 'C1', 'C2', 'C3']

distance_matrix = [
    [0, 4, 8, 6],
    [4, 0, 5, 7],
    [8, 5, 0, 3],
    [6, 7, 3, 0]
]

parcels = {
    'C1': {'value': 50, 'time': (9, 12), 'weight': 10},
    'C2': {'value': 60, 'time': (10, 13), 'weight': 20},
    'C3': {'value': 40, 'time': (11, 14), 'weight': 15}
}
vehicle_capacity = 30
