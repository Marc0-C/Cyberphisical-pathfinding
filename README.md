# Cyberphisical-pathfinding
Assignement 3


This is a MATLAB simulation of an agent moving across a 16 × 16 grid from a start cell **S** to a goal cell **G**.
The agent plans a shortest route with **A\***, moves along it one cell at a time, and reacts when an obstacle appears part-way through the journey:

- If the part of the route still ahead is unaffected, the route is kept.
- If the obstacle blocks it, a new route is planned from the agent's **current** cell.

---

## How to run

1. Open MATLAB in this folder. Every file must be in the same folder; no toolboxes beyond base MATLAB are needed.
2. In the Command Window, run:

   ```matlab
   path_gui
   ```

3. A GUI opens with the map and three buttons:

| Button | What it does |
|---|---|
| **Calculate Path** | Runs A\* from the agent's current cell to G and draws the route. |
| **Step** | Moves the agent one cell along the current route. |
| **Add Obstacle** | Loads one of the three obstacle maps (chosen at random, never the same one twice in a row), checks the remaining route and replans if needed. |

Status messages (route kept, route invalidated and replanned, obstacle on the agent, goal unreachable) are printed in the MATLAB **Command Window**.

### Obstacle cases (`course.m`)

Each case is stored as a complete map, so obstacles never accumulate between cases.

| Map | Extra blocked cells |
|---|---|
| `course_initial` | none |
| `course_obstacle_1` | row 9, columns 8–9 |
| `course_obstacle_2` | rows 5 and 9, columns 8–9 |
| `course_obstacle_3` | rows 2 and 9, columns 8–9 |

---

### Display legend

| Colour / mark | Meaning |
|---|---|
| White | free cell |
| Black | blocked cell |
| Green | S |
| Red cell | G |
| Coloured cells with numbers | cells reached by the search; the number is the steps from the planning cell |
| Red arrows | current route |
| Purple dot | agent |