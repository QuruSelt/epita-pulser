# Antenna Frequency Assignment using Quantum Computing

### Author:
SEFRIN Quentin

## Project Overview

This project has for goal to solve the **antenna frequency assignment problem** using **neutral atom quantum computing** with Pulser. The goal is to assign frequencies to telecommunications antennas such that interfering antennas use different frequencies, while minimizing the total number of frequencies used.

## Project Structure

```
.
├── assignment_file.ipynb     # Main Jupyter notebook with complete implementation
├── manual_positions.json          # Manually positioned atoms for quantum register
├── graph_data.json               # Original problem graph (antennas and interference)
├── final_coloring_solution.png   # Output visualization
└── README.md                     # This file
```

## Requirements

### Dependencies

```bash
pip install pulser emu-mps emu-sv
pip install networkx matplotlib numpy
pip install scikit-optimize
```

### Python Version

- Python 3.8 or higher

## How It Works

### 1. Graph Representation

The antenna interference problem is represented as a graph:

- **Vertices**: Antennas (28 total, numbered 1-28)
- **Edges**: Interference pairs (if two antennas interfere, there's an edge)
- **Positions**: Geographic coordinates (in micrometers)

### 2. Quantum Algorithm (QAOA-style)

The algorithm uses **Quantum Approximate Optimization Algorithm (QAOA)** to find independent sets:

1. **Register Setup**: Position atoms at antenna locations
2. **Pulse Design**: Create alternating pulses of:
    - Rabi frequency Ω (drives |g⟩ ↔ |r⟩ transitions)
    - Detuning δ (controls energy levels)
3. **Parameter Optimization**: Use Bayesian optimization to find best pulse timings
4. **Measurement**: Atoms in Rydberg state |r⟩ form an independent set
5. **Iteration**: Remove found set, repeat on remaining graph

### 3. Graph Coloring Solution

The iterative MIS algorithm produces a graph coloring:

- Each independent set = one frequency/color
- All antennas in the same set can use the same frequency
- Guarantees no interference within each frequency group

## Running the Project

### Step 1: Prepare Your Environment

```bash
# Clone/download the project
cd antenna-frequency-assignment

# Install dependencies
pip install pulser pulser-simulation networkx matplotlib numpy scikit-optimize
```

### Step 2: Launch Jupyter Notebook

```bash
jupyter notebook open_assignment_file.ipynb
```

### Step 3: View Results

Run all cells at once. The result should take about 5-7 minutes to run. Otherwise, some results should already be in the output cells.

After execution completes, you'll see the result where the project has stopped for now, which  is the coloration of around half of the graph.

## Understanding the Output

### Terminal Output

```
====================================================================================================
STEP 1
====================================================================================================
The nodes grouped together this step are: [17, 19, 21, 24, 27] with the bitstring 10101001001
====================================================================================================
STEP 2
...
```

Each step shows:

- Which antennas form an independent set
- The measured bitstring (1 = selected, 0 = not selected)

### Final Results

The `node_sets` variable contains the complete solution:

```python
[[17, 19, 21, 24, 27],  # Frequency 1: 5 antennas
 [18, 22, 25, 26, 28],  # Frequency 2: 5 antennas
 [23],                   # Frequency 3: 1 antenna
 [20]]                   # Frequency 4: 1 antenna
```

### Visualization

`final_coloring_solution.png` shows:

- **Colored nodes**: Each color = one frequency
- **Gray edges**: Valid (different frequencies)
- **Red edges**: Conflicts (should not appear!)
- **Legend**: Number of antennas per frequency

## Key Parameters

You can adjust this in **Cell 8** to change the starting graph:

```python
sub_vertices = [v for v in range(17, 29)]  # Antennas 17-28
``` 

## Validation

The project includes validation functions:

```python
# After Cell 8 completes, run:
verify_coloring(node_sets, graph['edges'])
```

This checks:

- No two interfering antennas have the same frequency
- All antennas are assigned
- Prints detailed conflict report if any found