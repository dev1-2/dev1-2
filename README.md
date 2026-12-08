<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,40:1f6feb,100:7b2ff7&height=230&section=header&text=dev1-2&fontColor=ffffff&fontSize=72&fontAlignY=34&desc=Robots%20%E2%80%A2%20Reinforcement%20Learning%20%E2%80%A2%20Custom%20Silicon&descSize=20&descAlignY=56" width="100%" />

<a href="https://pypi.org/project/sb3-to-mcu/"><img src="https://img.shields.io/badge/shipping-real_software-1f6feb?style=for-the-badge" /></a>
<img src="https://img.shields.io/badge/age-17-7b2ff7?style=for-the-badge" />
<img src="https://img.shields.io/badge/based_in-Bremen,_DE-0d1117?style=for-the-badge" />

<br/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=700&size=24&pause=1000&color=58A6FF&center=true&vCenter=true&width=720&lines=I+teach+robots+to+walk+with+reinforcement+learning.;I+design+the+PCBs+they+run+on.;I+run+neural+nets+on+%244+microcontrollers.;I+ship+open+source+the+world+can+pip+install." alt="Typing SVG" />

</div>

---

<div align="center">
<b>Self-taught engineer working across the entire stack of a physical robot</b> — the RL policy in simulation, the multi-layer board it runs on, and the firmware that ties them together. I only count a problem as solved when real hardware moves. Everything here is my own work.
</div>

<br/>

## ⚡ Flagship projects

<table>
<tr>
<td width="50%" valign="top">

### 🚀 [sb3-to-mcu](https://github.com/dev1-2/sb3-to-mcu)
[![PyPI](https://img.shields.io/pypi/v/sb3-to-mcu?label=pip%20install&color=1f6feb)](https://pypi.org/project/sb3-to-mcu/)

Run **Stable-Baselines3 policies on a $4 microcontroller**. One command turns a trained model into a single dependency-free C header — normalization, action scaling and int8 quantization built in — and **verifies the C against PyTorch to the 7th decimal**.

Published on PyPI · full test suite · CI · agent skill.

`Python` `C99` `RL` `TinyML` `ESP32`

</td>
<td width="50%" valign="top">

### 🦿 [Hexapod](https://github.com/dev1-2/Hexapod)

A six-legged robot built **end to end**. A ~7k-parameter policy trained with **PPO in MuJoCo** (~141M steps) learns to walk from only what the real robot can sense — small enough to run on the **ESP32-S3** itself.

Custom hexagonal mainboard: 18 servos, three isolated power domains, current sensing. KiCad, DRC-clean.

`MuJoCo` `PPO` `KiCad` `ESP32-S3`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Modular Dynamic Transformer <sub>research</sub>

Fighting **catastrophic forgetting** by spawning task-specific transformer adapters on the fly and routing inputs through a learned softmax router. Validated on a synthetic task suite — paper draft in progress.

`Transformers` `Continual Learning`

</td>
<td width="50%" valign="top">

### 🌊 [Hand-Gesture Fluid](https://github.com/dev1-2/hand-gesture-fluid-simulation)

A real-time **Navier-Stokes** fluid you stir and color with your bare hands over a webcam, tracked with MediaPipe. Pure Python, runs live.

`NumPy` `OpenCV` `MediaPipe`

</td>
</tr>
</table>

## 🛠️ Arsenal

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,cpp,c,js,pytorch,arduino,raspberrypi,linux,git,github,vscode,html,css&perline=13" />
</p>

<p align="center">
  <b>RL / ML</b> &nbsp;Stable-Baselines3 · MuJoCo · PPO · continual learning &nbsp;&nbsp;|&nbsp;&nbsp; <b>Hardware</b> &nbsp;KiCad · ESP32-S3 · multi-layer PCB · local LLMs (Ollama)
</p>

## 📊 By the numbers

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=dev1-2&show_icons=true&hide_title=true&hide_rank=false&theme=tokyonight&bg_color=0d1117&border_color=1f6feb&icon_color=7b2ff7&include_all_commits=true&count_private=true" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dev1-2&layout=compact&theme=tokyonight&bg_color=0d1117&border_color=1f6feb&langs_count=8" />

<img src="https://github-readme-streak-stats.demolab.com/?user=dev1-2&theme=tokyonight&background=0d1117&border=1f6feb&ring=7b2ff7&fire=7b2ff7&currStreakLabel=58a6ff" width="470" />

</div>

---

<div align="center">

### 🎯 Building the Hexapod toward its first physical run — open to AI / robotics internships.

<i>Open an issue on any repo to reach me.</i>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7b2ff7,60:1f6feb,100:0d1117&height=120&section=footer" width="100%" />

</div>
