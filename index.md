---
layout: home
title: ""
---

# CUE7-Slalom: Autonomous Navigation for a Wheel-Legged Humanoid Using RL and MPC

Each of CUE7's arms weighs about 9 kg and is driven by a separate task-specific controller. To support an extended demonstration, we developed a lower-body control system that uses reinforcement learning (RL) to maintain balance during upper-body motion and model predictive control (MPC) to follow the planned route accurately.

<video width="640" height="360" controls>
  <source src="./video/humanoids2026_video_compressed.mp4" type="video/mp4">
</video>

![Humanoidsポスター_1204](https://github.com/user-attachments/assets/563145bf-98fa-493c-9f18-5bbb983259e1)


# Torque-controlled Centroidal Dynamics QP-MPC

We developed a centroidal MPC controller that models the humanoid as a single rigid body, uses ground reaction forces as control inputs, and relies on a state estimator for the center of mass. In simulation, the controller enabled dynamic motions such as single-leg hopping, with both feet briefly off the ground. On the physical robot, we used a simplified joint friction model to compute compensation torques and verified that the robot could balance on one leg.

<video width="640" height="360" controls>
  <source src="../video/robomech2025_video_compressed.mp4" type="video/mp4">
</video>

![ロボメカ_ポスター_画像](https://github.com/user-attachments/assets/23b9208f-6ab5-4e69-8811-1c1754d7faff)


# 3D Vision Recognition and Online Motion Planning

My long-term research goal is to develop AI-powered robots that can operate autonomously in places with no prior maps and unreliable communications, such as earthquake-stricken areas, radioactively contaminated sites, underserved regions, and the Moon.

I accelerate 3D perception and motion planning so they can run concurrently in real time. This allows a humanoid robot to enter and navigate unfamiliar terrain on its own, without a preliminary survey by drones or external cameras.


[![](https://img.youtube.com/vi/-vjrfDbgqIA/0.jpg)](https://www.youtube.com/watch?v=-vjrfDbgqIA)

[![](https://img.youtube.com/vi/a1Q6IB2DRes/0.jpg)](https://www.youtube.com/watch?v=a1Q6IB2DRes)

[![](https://img.youtube.com/vi/eNSgVcE5eg4/0.jpg)](https://www.youtube.com/watch?v=eNSgVcE5eg4)

[![](https://img.youtube.com/vi/2rr84jnez4k/0.jpg)](https://www.youtube.com/watch?v=2rr84jnez4k)

[![](https://img.youtube.com/vi/q-xpZdomM0k/0.jpg)](https://www.youtube.com/watch?v=q-xpZdomM0k)


[YouTube](https://www.youtube.com/@masatotsuru558)

# Education

* Apr 2009 – Mar 2015: Osaka Meisei Gakuen Junior and Senior High School, Osaka, Japan
* Apr 2015 – Mar 2019: Department of Systems Science, School of Engineering Science, Osaka University, Japan
* Apr 2019 – Mar 2021: M.Eng. in Systems Innovation, Graduate School of Engineering Science, Osaka University, Japan (Advisor: Prof. Kensuke Harada)
* Apr 2021 – Mar 2024: Ph.D. in Engineering, Department of Systems Innovation, Graduate School of Engineering Science, Osaka University, Japan (Advisor: Prof. Kensuke Harada)

# Professional Experience

* Oct 2019 – Mar 2024: AIST–CNRS Joint Robotics Laboratory (JRL), Department of Information Technology and Human Factors, National Institute of Advanced Industrial Science and Technology (AIST), Japan
* Apr 2022 – Mar 2024: Research Fellow (DC2), Japan Society for the Promotion of Science (JSPS)
* Apr 2024 – Present: Frontier Research Center, Toyota Motor Corporation

# Selected Research Publications

* Leg Torque and Centroidal MPC-based Motion Control for a Humanoid Robot (ROBOMECH 2025)
* [Online Object Searching by a Humanoid Robot in an Unknown Environment](https://ieeexplore.ieee.org/document/9361266)
* [Online Multi-Contact Motion Replanning for Humanoid Robots with Semantic 3D Voxel Mapping: ExOctomap](https://www.mdpi.com/2541886)
* Additional conference presentations and awards
