# SeekWise: An Interactive Disk Scheduling Simulation System

**SeekWise** is an interactive desktop application built with Python and Tkinter that visualizes and compares classic operating system disk scheduling algorithms. It computes exact cylinder seek sequences, generates dynamic visual diagrams, and evaluates algorithm efficiency in real time.

---

## Key Features

* **Supported Disk Scheduling Algorithms:**
  * **FCFS (First-Come, First-Served):** Services disk I/O requests in the exact order they arrive in the queue.
  * **SSTF (Shortest Seek Time First):** Dynamically selects the pending request closest to the current read/write head position to minimize immediate seek distance.
  * **SCAN (Elevator Algorithm):** Moves the disk arm continuously in a chosen direction (`Toward Max` or `Toward Min`) until reaching the disk boundary, then reverses direction to service remaining requests.
  * **Compare All Mode:** Runs all three algorithms simultaneously on the same input dataset and highlights the most efficient algorithm with the lowest total head movement.
* **Dual Visualization Modes:**
  * **Movement Diagram:** Plots the disk cylinder axis at the top with a step-by-step directional zig-zag path showing exact head traversal.
  * **Gantt Chart:** Displays proportional horizontal blocks representing each seek operation, cumulative head movement, and cylinders reached.
* **Step-by-Step Breakdown Table:** Lists every individual seek step (`From Cylinder`, `To Cylinder`, and `|to − from|` head movement) alongside the total and average seek metrics.
* **Switchable UI Themes:** Includes built-in **Midnight (Dark)** and **Daylight (Light)** visual themes with instant live switching.
* **Input Validation:** Automatically checks for non-integer inputs, out-of-range cylinder requests, and invalid disk boundaries (`Disk Min >= Disk Max`).

---

## Prerequisites & Installation

No external third-party packages (`pip`) are required—the simulator runs entirely on Python's standard library (`tkinter`).

1. **Ensure Python 3 is installed** on your system (with `tcl/tk` enabled).
   * *Linux (Ubuntu/Debian) users:* If Tkinter is not pre-installed, run:
     ```bash
     sudo apt install python3-tk
     ```
2. **Clone or download** this repository:
   ```bash
   git clone [https://github.com/your-username/seekwise.git](https://github.com/your-username/seekwise.git)
   cd seekwise
