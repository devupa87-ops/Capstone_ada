# 📦 Mini-Courier Planner: DAA Capstone Project

**Course:** Design & Analysis of Algorithms (ETCCDA302)  
**Program:** B.Tech CSE & Specializations  
**University:** K.R. Mangalam University, Gurugram  
**Faculty:** Ruchika Bhakhar

**Team Members:**
- Adarsh Anand - 2501730393 (Project Lead, Phase 1 & 5)
- Rahul Kumar - 2501730394 (Phase 2: Sorting & DP)
- Dev Uppadhyay - 2501730498 (Phase 3: Graph & TSP)
- Shubham Dhar Dwivedi - 2501730420 (Phase 4: Benchmarking & QA)

---

## 📌 Problem Statement

The Mini-Courier Planner is designed to simplify courier dispatch planning by selecting suitable parcels and determining an efficient delivery route. It combines sorting, Dynamic Programming, shortest-path algorithms, and approximation techniques to simulate a basic intelligent courier management system.

---

## 🏗️ Phase 1: System Architecture & Design

The application follows a four-stage workflow:

1. **Input:** Loads parcel details, vehicle capacity, and a weighted delivery network from JSON files.
2. **Parcel Selection:** Merge Sort arranges parcels by deadline, while 0/1 Knapsack selects the subset with maximum priority within the vehicle's weight limit.
3. **Route Planning:** Dijkstra's algorithm calculates shortest paths, and the Nearest-Neighbor heuristic determines the delivery sequence.
4. **Output:** Displays selected parcels, total cargo weight, delivery route, total distance, and performance information.

---

## ⚙️ Algorithm Selection & Complexity

| Phase | Algorithm | Purpose | Time Complexity | Space Complexity |
|---|---|---|---|---|
| 2 | Merge Sort | Deadline-based parcel sorting | O(N log N) | O(N) |
| 2 | 0/1 Knapsack (DP) | Priority-based parcel selection | O(N × W) | O(N × W) |
| 3 | Dijkstra (Min-Heap) | Shortest-path calculation | O((V + E) log V) | O(V + E) |
| 3 | Nearest-Neighbor TSP | Delivery route construction | O(K²) | O(K) |

*Note: Nearest-Neighbor is an approximation heuristic and does not guarantee an optimal TSP route.*

---

## 🚀 Execution Steps

1. Clone the repository:

```bash
git clone https://github.com/rahulmldevai-cyber/Mini-Courier-Planner.git
```

2. Navigate to the project directory:

```bash
cd Mini-Courier-Planner
```

3. Install the required dependencies:

```bash
pip install -r requirements.txt
```

4. Execute the application:

```bash
python -m courier_planner.main
```

5. Run using the large dataset:

```bash
python -m courier_planner.main --dataset large
```

6. Execute the benchmark module:

```bash
python -m courier_planner.benchmark
```

---

## 📊 Phase 4: Performance Testing & Optimization

The application was evaluated using datasets containing 10, 50, 100, 200, and 500 parcels.

**Large Dataset Performance:**

| Parameter | Result |
|---|---:|
| Total Parcels | 500 |
| Selected Parcels | 85 |
| Vehicle Capacity | 150 kg |
| Total Priority | 2914 |
| Route Distance | 259 km |
| Total Runtime | Approximately 52.87 ms |

The benchmark module measures the execution time of individual algorithms and generates a runtime chart.

![Runtime Chart](courier_planner/runtime.png)

**Future Optimization Scope:**

- **Sorting:** Explore alternative sorting approaches for larger parcel collections.
- **Dijkstra:** Improve shortest-path performance for different graph structures.
- **TSP:** Apply 2-Opt local search to improve the generated delivery route.
- **Knapsack:** Explore 1D Dynamic Programming to reduce memory consumption.

---

## 📁 Repository Structure

```text
Mini-Courier-Planner/
│
├── courier_planner/
│   ├── main.py
│   ├── benchmark.py
│   ├── parcels.py
│   ├── sorting.py
│   ├── knapsack.py
│   ├── graph.py
│   ├── tsp.py
│   │
│   ├── data/
│   │   ├── small.json
│   │   └── large.json
│   │
│   └── runtime.png
│
├── requirements.txt
└── README.md
```

---

## 🎯 Conclusion

The project demonstrates how fundamental DAA techniques can be integrated into a practical courier planning application. By combining parcel sorting, capacity-based selection, shortest-path computation, and approximate route optimization, the system produces an organized dispatch plan.
