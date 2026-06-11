# Pioneer P3DX Robot Simulation - CoppeliaSim

Assignment 3 — Robotics and Automation  
Department of Electrical and Automation Engineering, Institut Teknologi Sepuluh Nopember (ITS)

---

## Description

A simulation program for the **Pioneer P3DX** mobile robot using **CoppeliaSim** via the Python Remote API. The robot is equipped with 16 ultrasonic sensors and can be operated either through keyboard control or autonomously via object following.

---

## File Structure

| File | Description |
|---|---|
| `main.py` | Main program — keyboard control & object following |
| `m_p3dx.py` | Pioneer P3DX module (sensors, motors, kinematics) |
| `mysim.py` | Alternative program with extended keyboard control |
| `sim.py` | CoppeliaSim Remote API library |
| `simConst.py` | CoppeliaSim Remote API constants |
| `remoteApi.dll` | Remote API binary (Windows) |
| `simscene.ttt` | CoppeliaSim scene file |

---

## Requirements

- Python 3.x
- CoppeliaSim (latest version, port `1998`)
- Python libraries:
  ```
  numpy
  keyboard
  ```

Install dependencies:
```bash
pip install numpy keyboard
```

---

## How to Run

1. Open CoppeliaSim and load the `simscene.ttt` scene
2. Start the simulation in CoppeliaSim (press Play)
3. Run the Python program:
   ```bash
   python main.py
   ```

> Make sure `sim.py`, `simConst.py`, and `remoteApi.dll` are in the same directory.

---

## Keyboard Controls (`main.py`)

| Key | Function |
|---|---|
| `W` | Move forward |
| `S` | Move backward |
| `A` | Turn left |
| `D` | Turn right |
| `C` | Toggle mode (Keyboard / Object Following) |
| `Q` | Quit program |

---

## Operating Modes

### 1. Keyboard Control (default)
The robot is controlled directly using the WASD keys.

### 2. Object Following Control
Activated by pressing `C`. The robot autonomously follows an object using a **P-Controller**:

- **Distance reference** (`dRef`): 0.5 m
- **Linear velocity control**: `v = K1 * (dRef - d)`
- **Angular velocity control**: `w = K2 * (QRef - q)`

Object distance and orientation are estimated using the front ultrasonic sensors (sensors 2–5).

---

## Ultrasonic Sensor Array

```
# # # # # # # # # # # # # # # # #
#  Ultrasound Array PioneerP3DX  #
#      Object Distance[x]        #
# # # # # # # # # # # # # # # # #
#    ╔══════════╦══════════╗    #
#    ║       11 ║ 12       ║    #
#    ║     10   ║   13     ║    #
#    ║   09     ║     14   ║    #
#  ╔═╣ 08       ║       15 ╠═╗  #
#  ║ ╠══════════╬══════════╣ ║  #
#  ║ ║ 07       ║       00 ║ ║  #
#  ╚═╣   06     ║     01   ╠═╝  #
#    ║     05   ║   02     ║    #
#    ║       04 ║ 03       ║    #
#    ╚══════════╩══════════╝    #
# # # # # # # # # # # # # # # # #
```

Maximum sensor range: **2.0 m** (default value when no object is detected).

---

## Robot Kinematics

Pioneer P3DX physical parameters:

| Parameter | Value |
|---|---|
| Wheel radius (`r`) | 0.0975 m |
| Body width (`L`) | 0.28 m |

**Forward Kinematics:**

$$\begin{bmatrix} v \\ \omega \end{bmatrix} = \begin{bmatrix} r/2 & r/2 \\ -r/2L & r/2L \end{bmatrix} \begin{bmatrix} \dot{\phi}_L \\ \dot{\phi}_R \end{bmatrix}$$

**Inverse Kinematics** is computed by inverting the above matrix to derive individual wheel angular velocities from the commanded `v` and `w`.

---

## Program Output

```
d = 0.52, q = 0.03, v = 0.01, w = -0.00
```

- `d` — estimated distance to object (m)
- `q` — estimated orientation relative to object
- `v` — robot linear velocity (m/s)
- `w` — robot angular velocity (rad/s)
