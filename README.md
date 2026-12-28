<p align="center">
  <a href="https://sajid448-sys.github.io/"><img src="./assets/banner.svg" alt="Sajid Baig: robotics, control, reinforcement learning. Open portfolio" width="100%"></a>
</p>

<p align="center">
  <a href="https://sajid448-sys.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-c2570c?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/sajid-baig-82229426a"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-c2570c?style=for-the-badge"></a>
  <a href="mailto:baigsajid448@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-c2570c?style=for-the-badge"></a>
</p>

```console
sajid@fuerth:~$ whoami
M.Sc. Electromobility student at FAU who makes cable-driven robots behave

sajid@fuerth:~$ jobs
[1]+  Running   63-muscle hand learning to grasp and lift    MuJoCo + PPO
[2]-  Done      tensegrity ankle control on real hardware    FAPS, FAU

sajid@fuerth:~$ cat /etc/motto
report the runs that failed too
```

### Projects

<p align="center">
  <a href="https://github.com/sajid448-sys/myohand-curriculum-rl"><img src="./assets/card-hand.svg" alt="MyoHand curriculum RL: reach 80%, grasp 62%, lift 34%. View the code" width="49%"></a>
  <a href="https://sajid448-sys.github.io/"><img src="./assets/card-ankle.svg" alt="Tensegrity ankle control: 4 of 5 pitch-hold runs passed. See it on my portfolio" width="49%"></a>
</p>

<details>
<summary><b>How does the hand learn to grasp?</b></summary>
<br>

The policy reads 148 values and sends muscle commands every 10 ms. It learns one stage at a time, without demonstrations.

| Stage | Task | Result |
|---|---|---|
| 1 | Reach | 80% success, mean final distance 3.2 cm |
| 2a | Grasp | Grip held in 62% of 50 test episodes, up from 20% in v1 |
| 2b | Lift | 100 g cube lifted at least 5 cm and held in 34% of 50 episodes |
| 3 to 5 | Moving objects, new shapes, camera detector | Planned |

Built with MuJoCo, MyoSuite, Gymnasium, Stable-Baselines3 and PyTorch.
</details>

<details>
<summary><b>How do three cables hold an ankle still?</b></summary>
<br>

The joint gets its stiffness from control instead of a rigid frame. Desired ankle torque is mapped to three cable tensions based on the current pose, and two IMUs estimate the orientation.

**Limits:** stick-slip friction remains, stiffness was not measured, and only one gait phase was tested.
</details>

<details>
<summary><b>What did I do before this?</b></summary>
<br>

- **LENZ Batteries, Bangalore:** BMS software engineer working on cell balancing, monitoring and protection functions
- **Bachelor's project:** pendulum tuned mass damper, from the Euler-Lagrange model to a 90 cm test frame with Arduino logging
</details>

### Tools

<p align="center">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-0d1117?style=for-the-badge&logo=cplusplus&logoColor=fb923c">
  <img alt="Python" src="https://img.shields.io/badge/Python-0d1117?style=for-the-badge&logo=python&logoColor=fb923c">
  <img alt="ROS 2" src="https://img.shields.io/badge/ROS%202-0d1117?style=for-the-badge&logo=ros&logoColor=fb923c">
  <img alt="CANopen" src="https://img.shields.io/badge/CANopen-0d1117?style=for-the-badge">
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-0d1117?style=for-the-badge&logo=pytorch&logoColor=fb923c">
  <img alt="MuJoCo" src="https://img.shields.io/badge/MuJoCo-0d1117?style=for-the-badge">
  <img alt="Stable-Baselines3" src="https://img.shields.io/badge/Stable--Baselines3-0d1117?style=for-the-badge">
  <img alt="Arduino" src="https://img.shields.io/badge/Arduino-0d1117?style=for-the-badge&logo=arduino&logoColor=fb923c">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-0d1117?style=for-the-badge&logo=linux&logoColor=fb923c">
  <img alt="Git" src="https://img.shields.io/badge/Git-0d1117?style=for-the-badge&logo=git&logoColor=fb923c">
</p>

<p align="center"><i>Based in Fürth, Germany. Open to robotics and control roles.</i></p>
