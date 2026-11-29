# Courier Delivery Planner

A Python practice implementation of the courier-planning assignment. It sorts parcels by deadline and priority, chooses a load with 0/1 knapsack, computes shortest paths with Dijkstra and builds a round trip using nearest neighbor.

## Run

```bash
python -m pip install -r requirements.txt
python courier_system.py
```

Use option 3 for the sample and option 4 for benchmarks. The sample has seven parcels, capacity 12 kg, maximum priority 34 and a 30 km route. Benchmarks use a fixed random seed and the median of three real measurements. The supplied output images are rendered from the actual program output, not desktop screenshots. Runtime varies by machine.

## Files

- `courier_system.py`: implementation
- `demo_output.txt`, `performance_output.txt`: recorded output
- `screenshots/`: rendered execution traces
- `runtime_results.csv`, `runtime_comparison.png`: benchmark results

Deadlines are sorting keys, not enforced arrival deadlines. Nearest neighbor is a heuristic. Review, run and adapt the implementation before individual submission, and follow your institution's rules on assistance.
