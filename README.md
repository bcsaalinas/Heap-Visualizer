# Heap Visualizer

Max-heap implementation with Pygame visualization. Built from scratch without using `heapq`.

## Requirements

- Python 3.x
- Pygame

```bash
pip install pygame
```

## Usage

Test the heap implementation:

```bash
python max_heap.py
```

Run the visualizer:

```bash
python main.py
```

## Controls

- `I` - Insert random value (1-99)
- `E` - Extract max
- `R` - Reset heap

## How it works

Array-based binary heap where:
- Parent of index `i`: `(i - 1) // 2`
- Left child of index `i`: `2 * i + 1`
- Right child of index `i`: `2 * i + 2`

Operations:
- `insert(value)`: Add element and sift up
- `extract_max()`: Remove root and sift down
- `peek()`: Get max without removing
