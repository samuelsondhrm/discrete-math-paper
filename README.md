# Production Scheduling with a Decision Tree

Plans the daily production of a metal roofing factory by sending each order through a decision tree of machine and operator checks.

<p align="center"><img src="docs/architecture.svg" alt="Decision flow: each order is sorted by product type, timed, checked for a free machine and enough operators, then scheduled, retried the next working day, or rejected if it needs more than 8 hours" width="860"></p>

Discrete Mathematics paper, ITB. The paper can be accessed publicly [HERE](https://informatika.stei.itb.ac.id/~rinaldi.munir/Matdis/2024-2025-2/Makalah2025/Makalah-Matdis-2025-IF-ITB%20(8).pdf)

This Python program simulates a basic production scheduling algorithm for a manufacturing company, PT Yane Manufaktur Indonesia. It efficiently manages various types of production orders, assigns them to available machinery, and allocates necessary human resources (operators) while calculating estimated completion times and power consumption.

The simulator features a decision-tree-like workflow to handle different product types, distinguishing between Forming processes (for products like Yane600, Yane672, Yane750, SD680, Kabe325) and Shearing & Bending processes (for Accessories). It prioritizes urgent orders and attempts to find the best available machine unit and operator slots for each task within daily work hours. If an order cannot be scheduled on the current day due to resource constraints, it's automatically pushed to the next available working day. An order that needs more than one working day (8 hours) can never fit, so it is rejected with a message that asks for smaller orders.

## How to Run

You only need Python 3. There are no packages to install.

```bash
python main.py
```

The program asks for each order in the terminal (in Indonesian): order ID, product type, material thickness, priority (`Normal` or `Mendesak`, which means urgent), and the length in meters or the number of bends. Type `selesai` as the order ID to finish. It then prints the schedule: machine, day, start and end minute, operators, and energy use in kWh.
