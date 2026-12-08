<div align="center">

# dev1-2

**Self-taught engineer building robots, the circuit boards inside them, and the AI that makes them move.**

Bremen, Germany · reinforcement learning · embedded systems · web

</div>

---

I work across the whole stack of a physical robot: the reinforcement-learning policy in
simulation, the multi-layer PCB it runs on, and the firmware that ties them together. I like
problems that only count as solved when real hardware moves. Everything below is my own work.

## Selected work

### [sb3-to-mcu](https://github.com/dev1-2/sb3-to-mcu) &nbsp;[![PyPI](https://img.shields.io/pypi/v/sb3-to-mcu?label=pypi&color=1f6feb)](https://pypi.org/project/sb3-to-mcu/)

A tool to run Stable-Baselines3 reinforcement-learning policies on microcontrollers. One command
turns a trained model into a **single dependency-free C header** — observation normalization, action
scaling and optional int8 quantization included — and verifies the generated C against
`model.predict()` to the 7th decimal. Published on PyPI, with a full test suite, CI and an agent skill.

<sub>`Python` · `C99` · `Reinforcement Learning` · `TinyML` · `ESP32`</sub>

### [Hexapod](https://github.com/dev1-2/Hexapod)

A six-legged robot I'm building end to end. A ~7k-parameter policy trained with **PPO in MuJoCo**
(~141M steps) learns to walk using only what the real robot can measure, so the same network fits on
an **ESP32-S3**. The custom hexagonal mainboard — 18 servos across three isolated power domains, with
current sensing — is designed in KiCad and passes DRC.

<sub>`MuJoCo` · `PPO` · `KiCad` · `ESP32-S3` · `Embedded C`</sub>

### Modular Dynamic Transformer &nbsp;<sub>research, private</sub>

A continual-learning prototype that fights **catastrophic forgetting** by allocating task-specific
transformer adapters on the fly and routing inputs with a learned softmax router. Validated on a
synthetic task suite; paper draft in progress.

<sub>`Python` · `Transformers` · `Continual Learning`</sub>

### [Hand-Gesture Fluid Simulation](https://github.com/dev1-2/hand-gesture-fluid-simulation)

A real-time **Navier-Stokes** fluid solver you stir and color with your bare hands over a webcam,
using MediaPipe hand tracking. Pure Python.

<sub>`Python` · `NumPy` · `OpenCV` · `MediaPipe`</sub>

## Toolbox

**Languages** Python · C / C++ · JavaScript · Java
**ML / RL** PyTorch · Stable-Baselines3 · MuJoCo · reinforcement learning · continual learning
**Hardware** KiCad · ESP32 / ESP32-S3 · Raspberry Pi · multi-layer PCB design · local LLMs (Ollama)
**Web** HTML / CSS · modern JS · static hosting

## Now

Building the Hexapod toward its first physical run, and open to **AI / robotics internships** and
research collaborations. Reach me by opening an issue on any repository.
