# RGB-D gantry

[Source and reproduction steps](https://github.com/cyanseek/workbenchmark-assembly/tree/64bf109131a1d265ce4b901b471f2b95610c9cc3/methods/rgbd_gantry) · [Per-task results](https://github.com/cyanseek/workbenchmark-assembly/blob/64bf109131a1d265ce4b901b471f2b95610c9cc3/methods/rgbd_gantry/results/tasks.csv) · [Trace checks](https://github.com/cyanseek/workbenchmark-assembly/blob/64bf109131a1d265ce4b901b471f2b95610c9cc3/methods/rgbd_gantry/results/traces.json)

Simulation submission by [cyanseek](https://github.com/cyanseek). One trial per task on the [400 public targets](https://github.com/WorkBenchMark/dataset/tree/589b3b930a290e479adf0c2ab0d100e2c96cb915/benchmark_tasks). Each tier averages 100 task values.

| Tier | Assembled | Success (%) | Execution accuracy (%) | Planning (s) | Wall time (s) | Stability violations (%) |
|---|---:|---:|---:|---:|---:|---:|
| 1 | 100/100 | 100.00 | 100.00 | 0.250 | 4.13 | 0.000 |
| 2 | 98/100 | 98.00 | 99.00 | 0.249 | 7.20 | 1.000 |
| 3 | 94/100 | 94.00 | 100.00 | 0.352 | 30.85 | 0.000 |
| 4 | 81/100 | 81.00 | 95.09 | 0.500 | 58.83 | 0.182 |
| **Overall** | **373/400** | **93.25** | **98.52** | **0.338** | **25.25** | **0.295** |

## Method

A four-axis Cartesian gantry grips the central studs with four motorized jaws. A single calibrated overhead RGB-D observation gives colour, stud pattern and orientation. A minimum-cost assignment matches detections to target bricks of the same shape and colour. The controller then plans all transfers, pressing each layer into place. A separate process builds the scene from the recorded starting layout. The solver receives the image, camera calibration and target attributes without object IDs. The evaluator treats equal shapes of the same colour as interchangeable before motion. It gets no state updates during execution.

## Setup and checks

- Custom MuJoCo 3.11.0 workcell under [Section 3](https://arxiv.org/html/2606.19358) with two covered 24 × 24 feed plates, one studded 24 × 24 assembly plate and ideal camera calibration. It uses the [plastic contact model from the robot repository](https://github.com/WorkBenchMark/robot/tree/c008edecdee8753ce5b63eecdea647f35759d158). This setup differs from the LIBERO baseline in hardware, sensing and scoring implementation.
- The evaluator fixes correspondence before motion and checks the literal catalog poses, connected support, pressing and release after 0.5 s and 1.0 s of settling. Transfer checks include jaw contacts and a 0.5 mm penetration cap. Accuracy counts target connections correct at both checks. The stability violation rate is the fraction of bricks on the assembly plate outside the largest connected component at the second check. [Scoring details](https://github.com/cyanseek/workbenchmark-assembly/tree/64bf109131a1d265ce4b901b471f2b95610c9cc3/methods/rgbd_gantry#scoring).
- All 27 failures are included. One scene fails inventory detection, five exceed the penetration cap, eleven further assemblies lack the required support or connectivity, and ten miss the catalog height tolerance.
- AMD Ryzen 7 9700X, WSL2 with Ubuntu 24.04, Python 3.11.15, software rendering via Mesa 25.2.8 llvmpipe. One low-priority worker and single-threaded numerical libraries on a shared desktop. Planning includes rendering, perception and trajectory generation. Wall time includes model setup, planning, execution and settling.
