# FactoryBot Dataset Examples

This directory contains example usage scripts and sample outputs.

## Quick Examples

### 1. Generate a Small Test Dataset

```bash
cd ..
python generate_dataset.py \
    --num_benchmarks 10 \
    --size 5-10 \
    --wall_density 0.2 \
    --region_ratio 0.01 \
    --min_distance_ratio 0.1 \
    --max_distance_ratio 0.2 \
    --output examples/test_dataset
```

### 2. Python API Usage

```python
import sys
sys.path.append('..')

from factorybot import random_grid_with_buechi_region_meanpayoff_region as MPBuechi

# Generate a single grid instance
size = 15
wall_density = 0.2
region_ratio = 0.01
min_distance = size * 0.1
max_distance = size * 0.2

grid, robot_position, overlay = MPBuechi(
    size=size,
    wall_density=wall_density,
    region_ratio=region_ratio,
    min_distance=min_distance,
    max_distance=max_distance,
    ignore_attributes=True,
    probabilistic_ratio=0.05
)

print(f"Generated grid of size: {len(grid)}x{len(grid[0])}")
print(f"Robot starting position: {robot_position}")
print(f"Grid overlay shape: {len(overlay)}x{len(overlay[0])}")
```

### 3. Inspect Generated Grid

```python
import json

# Load a generated benchmark
with open('test_dataset/mpBuechi_s=10_wd=0.2_rr=0.01_midr=0.1_madr=0.2_i=0.json', 'r') as f:
    data = json.load(f)

print(f"Grid size: {data['size']}")
print(f"Robot position: {data['robot_position']}")
print(f"Grid dimensions: {len(data['grid'])}x{len(data['grid'][0])}")

# Count cells by type
total_walls = sum(1 for row in data['grid'] for cell in row if cell.get('is_wall', False))
print(f"Total walls: {total_walls}")
```

## Sample Output

See [sample_grid.json](sample_grid.json) for an example of the output format.
