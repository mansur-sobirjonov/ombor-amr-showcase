# OmborAMR: pallet robot fleet simulation

OmborAMR is fleet software for autonomous pallet robots, developed and tested in Gazebo. It takes a "move pallet A to B" order, assigns it to a robot, plans the route, keeps robots out of each other's way, and tracks the order until the pallet is in place.

![Two pallet robots working in the same warehouse](media/demo.gif)

*The start of a recorded Gazebo run at 20x speed. [The full run at 10x](media/demo.mp4) (48 s) completes both transfers on the first attempt, including a deadlock that one robot resolves by backing off.*

> **Status:** simulation prototype. It has not been tested on physical robots and has no safety certification. The source code is private; this repository shows what the system does and how it performs.

## What it does

- **Fleet manager:** assigns orders by priority and distance, and handles charging and parking.
- **Traffic control:** robots reserve short pieces of a route graph, release them as they pass, and resolve deadlocks by rerouting or backing off.
- **Missions:** behavior trees for picking, carrying and placing pallets on three rack levels, with docking retries.
- **Localization:** wheel odometry combined with LiDAR scan matching. Robot control does not use the simulator's true position.
- **Warehouse management:** slots, stock, orders and reservations in SQLite. Interrupted orders go to an explicit recovery state.
- **REST API:** token-protected, with idempotent transfer requests, so a repeated request does not create a second order.
- **Web panel:** live map, orders, robot state and manual control.

## Architecture

```mermaid
flowchart TB
    EXT["External WMS / ERP"] -->|REST API| API["Integration API"]
    OP["Operator"] --> WEB["Web panel"]
    API --> WMS["WMS<br/>orders, stock, reservations"]
    WEB --> WMS
    WMS --> FLEET["Fleet manager<br/>dispatch, charging, parking"]
    FLEET <--> TRAFFIC["Graph traffic control<br/>reservations, deadlock resolution"]
    FLEET --> BT["Behavior tree missions<br/>pick, carry, place"]
    BT --> ADAPTER["Robot adapter"]
    ADAPTER --> R1["Pallet robot 1"]
    ADAPTER --> R2["Pallet robot 2"]
    R1 --- SIM["ROS Noetic + Gazebo"]
    R2 --- SIM
```

The external system in the diagram is the intended use; no customer system has been connected yet.

## Results

### Two robots in Gazebo

Each trial gives two robots two random transfers at the same time. Both traffic modes ran the same 10 seeds with the same transfers.

| Traffic mode | Trials passed | Transfers completed | Robot outlines overlapping |
|---|---|---|---|
| Zone-based (previous) | 4 / 10 | 9 / 20 | 0 |
| **Graph-based (current)** | **9 / 10** | **18 / 20** | **0** |

The one failed graph trial was a pallet that did not release after placement. Ten seeds is a small sample, so treat this as an early result.

### Scaling, in a simplified traffic simulator

This simulator models robot motion and reservations without full physics. Every run has 24 transfers.

| Robots | Runs finished | Median transfers per hour |
|---|---|---|
| 2 | 40 / 40 | 20.6 |
| 3 | 40 / 40 | 22.6 |
| 4 | 35 / 40 | 21.8 |

Throughput stops growing at four robots because this layout has only two cross-aisles. In the five unfinished runs, robots jammed in one of them and waited without colliding.

## Known limits

- Simulation only, on one two-robot warehouse layout.
- Pallet grip is simplified with a custom Gazebo plugin.
- Docking still fails occasionally, and the cause is not yet known.
- Built on ROS Noetic, which is past end of life. Moving to ROS 2 is planned.

## Next steps

1. Control third-party robots through the VDA 5050 interface standard.
2. Move the simulation to ROS 2 and a current Gazebo release.
3. Run longer campaigns with more robots and injected faults.
4. Test on a physical robot.

## Tech stack

Python · C++ · ROS Noetic · Gazebo 11 · Flask · SQLite · GitHub Actions

---

Built by [Mansur](https://github.com/mansur-sobirjonov). © 2026, all rights reserved.
