# myRobotArm

Python control backend and Arduino firmware for a 3-DOF robotic arm with gripper, featuring kinematics, inverse dynamics, trajectory planning, and real-time WebSocket control.

Designed to work together with the [robot_ui](https://github.com/metehanbucan/robot_ui) React dashboard.

## Features

- **Kinematics:** Forward kinematics (`fk.py`), analytic inverse kinematics (`ik.py`), Jacobian (`jacobian.py`), and Lie group utilities (`so3.py`, `se3.py`)
- **Trajectory Planning:** Trapezoidal velocity profile trajectory generation (`trajectory.py`)
- **Dynamics:** Inverse dynamics joint torque computation (`dynamic.py`) for $\tau_1, \tau_2, \tau_3$
- **WebSocket Server:** Asynchronous WebSocket server (`server.py`, port `8765`) streaming torque telemetry and execution progress to the frontend
- **Hardware Control:** Angle-to-motor mapping (`angle_transforms.py`) and serial communication (`arduino_serial.py`, `motor_send.py`) with Arduino firmware (`sketch_mar27a/`)

## Tech Stack

- **Backend:** Python, NumPy, `websockets`, `pyserial`
- **Hardware:** Arduino (`sketch_mar27a/`)
- **Frontend:** [robot_ui](https://github.com/metehanbucan/robot_ui)

## Getting Started

```bash
# Clone the repository
git clone https://github.com/metehanbucan/myRobotArm.git
cd myRobotArm

# Create and activate a virtual environment
python -m venv venv
venv\Scripts\activate  # Linux/macOS: source venv/bin/activate

# Install dependencies
pip install -r requirements.txt
```

### Running the WebSocket Control Server

1. Upload the Arduino sketch inside `sketch_mar27a/` to your board.
2. Update the serial port in `server.py` (default: `COM11`, baud rate `115200`).
3. Start the server:

```bash
python server.py
```

The server listens on `ws://localhost:8765` for motion sequences from the UI.

## Project Structure

```text
myRobotArm/
├── server.py             # Async WebSocket server & Arduino bridge
├── main.py               # Standalone control / test entry point
├── robot_config.py       # Screw axes (SList), link frames (MList), inertia (GList)
├── fk.py / ik.py         # Forward & analytic inverse kinematics
├── dynamic.py            # Inverse dynamics torque solver
├── trajectory.py         # Trapezoidal trajectory generator
├── jacobian.py           # Spatial/body Jacobian utilities
├── so3.py / se3.py       # SO(3) and SE(3) Lie group operations
├── angle_transforms.py   # Joint angle to servo motor mapping
├── arduino_serial.py     # Serial interface utilities
└── sketch_mar27a/        # Arduino firmware
```
