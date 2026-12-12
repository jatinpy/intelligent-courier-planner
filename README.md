# Intelligent Courier Planning System (DAA Capstone Project)

A Python prototype developed for the **Design and Analysis of Algorithms (DAA) Capstone Assignment** that generates an optimized parcel packing plan and an ordered multi-stop delivery route from a central depot. The system integrates **Merge Sort**, **0/1 Knapsack (Dynamic Programming)**, **Dijkstra's Shortest Path Algorithm**, and **Nearest-Neighbor TSP Approximation**, alongside visual runtime benchmarking.

---

## Project Structure

```text
intelligent-courier-planner/
├── courier_planner.py    # Core algorithm pipeline (Merge Sort, 0/1 Knapsack, Dijkstra, TSP)
├── generate_chart.py     # Benchmark runner & runtime comparison graph generator
├── runtime_chart.png     # Generated scalability & performance visualization
├── sample_dataset.json   # Primary test dataset (parcels, van capacity, city graph)
├── same_dataset.json     # Secondary validation dataset
└── README.md             # Project documentation & phase-wise analysis
