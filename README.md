<img width="1227" height="1545" alt="image" src="https://github.com/user-attachments/assets/61d25a0e-8139-48ac-889a-94d1a08c8c51" /># Advent of Code 2026

My solutions to [Advent of Code 2026](https://adventofcode.com/2026), in Python notebooks that run in Google Colab.

| Day | Puzzle | Solution | Approach |
|-----|--------|----------|----------|
| 1 | [Dusty Shed](https://adventofcode.com/2026/day/1) | [day01.ipynb](day01.ipynb) | Frequency count; top-3 / bottom-3 with a heap |
| 2 | [Fulminating Farmland](https://adventofcode.com/2026/day/2) | [day02.ipynb](day02.ipynb) | Distances with mod 6 (vectorized with NumPy); greedy order taken one color at a time |
| 3 | [Foggy Forest](https://adventofcode.com/2026/day/3) | [day03.ipynb](day03.ipynb) | Row-pair lookup (axis-aligned); every tree pair as an edge + 90° rotation, vectorized with NumPy | 4 | [Perilous Pier](https://adventofcode.com/2026/day/4) | [day04.ipynb](day04.ipynb) | Shortest repeating pattern via checking each offset slice; Part 2 with FFT mismatch counting at every distance, O(N log N) |

## Running a notebook
1. Open the notebook in Colab (File → Open notebook → GitHub tab).
2. Run all cells. When it asks, upload your puzzle input.

Puzzle inputs are not committed, at the Advent of Code author's request. Get yours from the puzzle page.
