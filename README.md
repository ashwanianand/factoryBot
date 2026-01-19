# FactoryBot Dataset Generator

A Python package for generating random grid-based benchmark datasets with Büchi acceptance conditions and mean payoff objectives. These benchmarks are designed for evaluating runtime shielding techniques in grid environments with complex temporal and reward-based objectives.

## Overview

This package generates grid-based environments where:
- **Grid Structure**: Random 2D grids with configurable walls and obstacles
- **Büchi Regions**: Areas that must be visited infinitely often (liveness objective)
- **Mean Payoff Regions**: Areas with positive rewards (optimization objective)
- **Configurable Distance**: Control the spatial relationship between Büchi and mean payoff regions
- **Probabilistic Elements**: Optional stochastic transitions

## Quick Start

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/factoryBot-dataset.git
cd factoryBot-dataset

# Install dependencies
pip install -r requirements.txt
```

### Generate Your First Dataset

```bash
# Generate 100 small grids with close regions
python generate_dataset.py \
    --num_benchmarks 100 \
    --size 10-20 \
    --wall_density 0.2 \
    --region_ratio 0.01 \
    --min_distance_ratio 0.1 \
    --max_distance_ratio 0.2 \
    --output my_dataset
```

## Usage

### Command Line Interface

```bash
python generate_dataset.py [OPTIONS]
```

#### Required Arguments

| Argument | Type | Description |
|----------|------|-------------|
| `--num_benchmarks` | int | Number of benchmark instances to generate |
| `--size` | str | Grid size range (format: "min-max", e.g., "10-100") |
| `--wall_density` | float | Density of walls (0.0 to 1.0) |
| `--region_ratio` | float | Ratio of Büchi vertices in the grid |
| `--min_distance_ratio` | float | Minimum distance ratio between regions |
| `--max_distance_ratio` | float | Maximum distance ratio between regions |
| `--output` | str | Output directory path |

#### Optional Arguments

| Argument | Type | Default | Description |
|----------|------|---------|-------------|
| `--probabilistic_ratio` | float | 0.0 | Probability of stochastic transitions |
| `--ignore_attributes` | bool | True | Whether to ignore CSS attributes |

### Python API

```python
from factorybot import random_grid_with_buechi_region_meanpayoff_region as MPBuechi

# Generate a single grid
size = 20
wall_density = 0.2
region_ratio = 0.01
min_distance = 2
max_distance = 5

grid, robot_position, overlay = MPBuechi(
    size=size,
    wall_density=wall_density,
    region_ratio=region_ratio,
    min_distance=min_distance,
    max_distance=max_distance,
    ignore_attributes=True,
    probabilistic_ratio=0.05
)
```

## Examples

### Example 1: Small Grids with Close Regions

Useful for quick testing and development:

```bash
python generate_dataset.py \
    --num_benchmarks 500 \
    --size 5-15 \
    --wall_density 0.2 \
    --region_ratio 0.01 \
    --min_distance_ratio 0.1 \
    --max_distance_ratio 0.2 \
    --output small_close_dataset
```

### Example 2: Large Grids with Distant Regions

Challenging benchmarks for scalability testing:

```bash
python generate_dataset.py \
    --num_benchmarks 500 \
    --size 50-100 \
    --wall_density 0.2 \
    --region_ratio 0.01 \
    --min_distance_ratio 0.7 \
    --max_distance_ratio 0.9 \
    --output large_far_dataset
```

### Example 3: Dense Grids with Probabilistic Transitions

Complex environments with stochastic behavior:

```bash
python generate_dataset.py \
    --num_benchmarks 200 \
    --size 20-40 \
    --wall_density 0.4 \
    --region_ratio 0.02 \
    --min_distance_ratio 0.3 \
    --max_distance_ratio 0.6 \
    --probabilistic_ratio 0.1 \
    --output dense_stochastic_dataset
```

## Output Format

### Directory Structure

```
output_directory/
├── mpBuechi_s=15_wd=0.2_rr=0.01_midr=0.1_madr=0.2_i=0.json
├── mpBuechi_s=18_wd=0.2_rr=0.01_midr=0.1_madr=0.2_i=1.json
├── ...
└── temp/
    ├── mpBuechi_s=15_wd=0.2_rr=0.01_midr=0.1_madr=0.2_i=0.json
    └── ...
```

### JSON File Format

Each generated file contains:

```json
{
  "size": 15,
  "grid": [
    [
      {"is_wall": true, "is_wall_editable": false, "cell_color": 0, "owner": 0, "weight": []},
      ...
    ],
    ...
  ],
  "robot_position": [5, 7]
}
```

### Grid Cell Properties

- `is_wall`: Boolean indicating if the cell is a wall
- `is_wall_editable`: Whether the wall can be modified (not modifiable, it is a corner)
- `cell_color`: Visual color identifier
- `owner`: Player ID (0 for robot, 2 for probabilistic)
- `weight`: Array of weights `[mean_payoff_value, parity_value]`
  - `weight[0]`: Mean payoff (1 for reward region, 0 otherwise)
  - `weight[1]`: Parity value (2 for Büchi region, 1 otherwise)

### Overlay Files

The `temp/` directory contains overlay visualizations showing region placement:
- `0`: Empty cells
- `1`: Mean payoff region (positive rewards)
- `2`: Büchi region (must visit infinitely often)

## Dataset Parameters Explained

### Grid Size (`--size`)
- Format: `"min-max"` (e.g., `"10-100"`)
- Each benchmark gets a random size in this range
- Actual grid dimensions: `(2 * size + 1) × (2 * size + 1)`
- Larger grids = harder problems

### Wall Density (`--wall_density`)
- Range: `0.0` to `1.0`
- `0.0`: No obstacles (easy navigation)
- `0.5`: Heavily obstructed (challenging)
- Affects difficulty and path planning

### Region Ratio (`--region_ratio`)
- Proportion of cells in each special region
- `0.01` = 1% of grid is special region
- Smaller ratios = harder to find objectives

### Distance Ratios
- **Min Distance Ratio**: Minimum separation between Büchi and mean payoff regions
- **Max Distance Ratio**: Maximum separation between Büchi and mean payoff regions
- Measured as fraction of grid size
- Examples:
  - `0.1-0.2`: Regions very close (easy)
  - `0.7-0.9`: Regions far apart (hard)

### Probabilistic Ratio (`--probabilistic_ratio`)
- Probability that a cell has stochastic transitions
- `0.0`: Fully deterministic
- `0.1`: 10% of cells are probabilistic
- Higher values = more uncertainty

## Advanced Features

### Custom Region Placement

Use the Python API for fine-grained control:

```python
from factorybot import create_grid_overlay

# Create overlay with specific distance constraints
size = 30
region_size = 5
min_distance = 10
max_distance = 20

overlay = create_grid_overlay(size, region_size, min_distance, max_distance)
```

### Multi-Objective Grids

Generate grids with multiple Büchi objectives:

```python
from factorybot import random_multi_objective_grid_generator

grid, position, overlays = random_multi_objective_grid_generator(
    size=25,
    wall_density=0.3,
    probabilitstic_nodes=0.1,
    num_of_buechi=3,  # Three Büchi objectives
    buechi_probability=0.1,
    ignore_attributes=True
)
```

## Citation

If you use this dataset generator in your research, please cite:

```bibtex
@misc{anand2025followstarsdynamicomegaregular,
      title={Follow the STARs: Dynamic $\omega$-Regular Shielding of Learned Policies}, 
      author={Ashwani Anand and Satya Prakash Nayak and Ritam Raha and Anne-Kathrin Schmuck},
      year={2025},
      eprint={2505.14689},
      archivePrefix={arXiv},
      primaryClass={cs.AI},
      url={https://arxiv.org/abs/2505.14689}, 
}
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

This dataset generator was developed as part of research on runtime shielding with templates for multi-objective specifications. See [MARG](https://github.com/ashwanianand/marg) for details.

---

