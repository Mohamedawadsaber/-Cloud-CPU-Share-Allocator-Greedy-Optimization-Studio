# ☁️ Cloud CPU Share Allocator — Greedy Optimization Studio

An interactive desktop GUI application built with **Python**, **Tkinter**, **Matplotlib**, and **Seaborn** that models cloud CPU core allocation as a **Fractional Knapsack** problem using a greedy algorithm (`O(n log n)` time complexity).

## ✨ Key Features
- **Greedy Allocation Engine (`CPUAllocator`)**: Ranks competing services in descending order of **value density** (`v_i / c_i`), allocates full shares while capacity allows, and assigns a fractional share to the boundary service to maximize total priority value.
- **Interactive Controls & Benchmarks**: Adjust cluster CPU capacity (`W`), switch between built-in benchmark scenarios (`64 Cores` and `128 Cores`), or add, select, delete, and clear services dynamically.
- **Visual Analytics Dashboard**: Real-time charts comparing **Requested vs. Allocated Cores**, **Value Density Ranking**, and **Cluster CPU Utilization** (active shares vs. idle capacity).
- **Detailed Allocation Table**: Interactive tabular breakdown showing requested cores, allocated cores, allocation percentage, value gained, and allocation status (`Full Share`, `Fractional`, or `Queued`).

## 🛠️ Tech Stack
- **Language**: Python
- **GUI**: Tkinter / `ttk`
- **Visualization**: Matplotlib & Seaborn

## 🚀 How to Run
```bash
pip install matplotlib seaborn
python app.py
