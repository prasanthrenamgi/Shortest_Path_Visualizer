# Shortest Path Visualizer 🗺️

An interactive web-based application that visualizes shortest path algorithms on graphs. Explore how different algorithms find optimal routes between source and destination nodes through step-by-step execution and visual representations.

## 🚀 Features

- **Shortest Path Algorithms:** Implementation of Dijkstra's and Bellman-Ford algorithms.
- **Interactive Visualization:** Watch algorithms explore nodes and edges step by step.
- **Pathfinding:** Find the shortest route between selected source and destination nodes.
- **Algorithm Comparison:** Compare the execution and results of different shortest path algorithms.
- **Graph Representation:** Work with weighted graphs and connected nodes.
- **Dynamic Interface:** Interactive graph visualization with clear path highlighting.
- **Performance Analysis:** Understand algorithm execution and shortest path results.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Backend:** Flask
- **Frontend:** HTML, CSS, JavaScript
- **Graph Processing:** NetworkX
- **Data Format:** JSON

## 📂 Project Structure

```text
Shortest_Path_Visualizer/
│
├── algorithms/
│   ├── dijkstra.py
│   └── bellman_ford.py
│
├── backend/
│   ├── app.py
│   └── graph_builder.py
│
├── frontend/
│   ├── index.html
│   ├── style.css
│   └── script.js
│
├── data/
│   └── graph_data.json
│
├── tests/
│
├── requirements.txt
├── run.ps1
└── README.md
```

*Note: The structure above is illustrative. Adjust filenames to match the actual repository.*

## ⚙️ Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/prasanthrenamgi/Shortest_Path_Visualizer.git
cd Shortest_Path_Visualizer
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

### 3. Activate the virtual environment

**Windows:**
```bash
venv\Scripts\activate
```

**macOS/Linux:**
```bash
source venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the application

```bash
python backend/app.py
```

### 6. Open in browser

```text
http://127.0.0.1:5000/
```

## 🧠 Algorithms Used

### Dijkstra's Algorithm
Finds the shortest path from a source node to other nodes in a graph with non-negative edge weights.

### Bellman-Ford Algorithm
Calculates shortest paths in weighted graphs and supports negative edge weights, while detecting reachable negative-weight cycles.

## 🎯 Project Objective

The primary objective is to make graph-based shortest path algorithms easier to understand through interactive visualization. The project demonstrates graph traversal, algorithmic problem-solving, and the practical application of data structures and algorithms.

## 🔮 Future Enhancements

- Support for additional pathfinding algorithms.
- Custom graph creation.
- Improved visualization controls.
- Advanced algorithm performance comparison.
- Enhanced user interface.

## 👨‍💻 Author

**Prasanth Renamgi**

GitHub: [@prasanthrenamgi](https://github.com/prasanthrenamgi)

---

*This project is intended for educational purposes and demonstrates the practical implementation and visualization of graph algorithms.*
