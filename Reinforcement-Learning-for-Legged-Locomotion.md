# Introduction

Unlike wheels, limbs allow for selective contact with the ground, enabling traversal over obstacles, stairs, and uneven terrain. Replicating these capabilities in robotic systems could expand the range of environments in which autonomous machines can operate.

However, achieving locomotion in legged systems presents a substantial engineering challenge, as they must coordinate multiple joints, maintain balance, and adapt to constantly changing interactions with their surroundings. Despite recent advances, such as HONOR's humanoid robot Lightning breaking the half-marathon human record, these milestones often occur in relatively structured environments (Figure 1) [1]. Even commercial quadrupedal robots such as Boston Dynamics’ Spot struggle in rocky terrain [2]. Achieving reliable and autonomous locomotion across diverse and dynamic environments remains a significant hurdle.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/f7dfbee6-6b59-46cf-adf4-a318ad6432a3"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 1. HONOR Robotics D1 crossing the finish line at the 2026 Beijing E-Town Humanoid Robot Half-Marathon, breaking the human half-marathon world record. From [1].</em>
</p>

Reinforcement learning (RL) has emerged as a powerful tool for developing robust and adaptable locomotion policies. This article examines the architectures and training design choices of modern RL-based locomotion systems.

# Reinforcement Learning

## Background

Reinforcement learning allows a legged robot to learn through trial and error by interacting with its environment [3]. The robot selects from its action space, the set of possible commands, such as joint-position or motor-torque commands. Afterwards, the robot receives a reward, a quantity that evaluates its behavior based on objectives such as tracking commanded velocities, minimizing energy consumption, and maintaining a desired body orientation [4]. The goal is to maximize the expected cumulative discounted reward, the sum of rewards over time with higher weight on immediate rewards [3]. Figure 2 illustrates this control loop.

<p align="center">
  <img width="450" alt="RL diagram" src="https://github.com/user-attachments/assets/162b1fd6-a2fe-4751-8c67-a35f6fc324f8" />
</p>
<p align="center">
  <em>Figure 2. Reinforcement learning control loop for legged locomotion. Adapted from [5] and [4].</em>
</p>
We can state the problem as a partially observable Markov decision process (POMDP). In a Markov decision process, the next state and reward depend only on the current state and action. A POMDP accounts for the fact that the robot relies on partial, imperfect observations rather than a complete state [4].

Formally, the aim is to find the policy (a rule for selecting actions) that maximizes the objective function:

$$ \max_{\pi} J(\pi) = \mathbb{E}_{\tau \sim p_{\tau}(\cdot \mid \pi)} \left[\sum_{t=0}^{\infty} \gamma^t r(s_t,a_t)\right] \qquad$$

where the right side is the expected cumulative reward based on trajectories $\tau$, or sequences of observations, actions, and rewards generated as the robot executes its policy, sampled from a distribution of all possible trajectories given a policy. The $r(s,a)$ is the reward function, $s_t$ is the state at time $t$, $a_t$ is the action at time $t$, and $\gamma$ is the discount controlling the importance of future rewards [3].

RL algorithms can be broadly classified as model-free or model-based (Figure 3) [6].

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/c21f1438-f380-4366-bc47-021794c6872b"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 3: Tree diagram of model-Free and model-based RL algorithms. From [6].</em>
</p>

## Model-Free RL

Model-free RL does not explicitly use an environment model, which consists of a state-transition function that predicts the next state given the current state and action, and a reward function. Two major approaches are policy optimization and Q-learning [6].

### Policy Optimization

Policy optimization directly updates the policy to maximize expected cumulative discounted reward. Many such algorithms are on-policy, learning from experiences collected using the current policy [6]. Proximal policy optimization (PPO) maximizes a surrogate objective, an approximation of the original performance objective that enables policy improvement using prior experiences. PPO uses clipping to discourage excessively large changes in action probabilities between policy updates, improving training stability [7].

The original PPO paper demonstrated PPO’s applicability to locomotion by training simulated humanoids to run toward changing targets and recover from external disturbances (Figure 4) [7]. PPO is popular for its reliable convergence and adaptability to different neural network architectures [4].

<p align="center">
  <img width="1200" alt="PPO humanoid locomotion" src="https://github.com/user-attachments/assets/4c24b654-08ad-4e24-a657-7c42e3357cdb" />
</p>
<p align="center">
  <em>Figure 4. PPO-trained humanoid locomotion in simulation tracking a moving target. From [7].</em>
</p>

### Q-Learning

Q-learning employs a Q-function that estimates the expected cumulative discounted reward from taking a particular action in a given state and following a policy thereafter. The policy can be obtained indirectly by selecting the action that maximizes the Q-function [6].
The drawback of Q-learning is that it requires computing the argmax of the Q-function, or the action that maximizes its value. This is computationally challenging in continuous robot action spaces because infinitely many actions are possible [6].

### Policy Optimization vs. Q-Learning
Policy optimization generally offers greater training stability, while off-policy Q-learning can achieve greater sample efficiency, or learning effectiveness per unit of experience, by reusing data collected by previous policies [6].

Deep Deterministic Policy Gradient (DDPG) combines policy optimization and Q-learning to handle continuous actions while retaining off-policy sample efficiency. It learns a Q-function and a policy network that directly selects actions, avoiding an argmax [8].
The original DDPG paper trained a simulated biped to move forward using a six-dimensional action space. Discretizing each command into five values would yield 15,625 combinations. DDPG avoids discretization by generating continuous actions directly. Its best-performing policies exceeded the model-based planning baseline across all three tasks in Table 1 [8].

<div align="center">
<table>
  <tr>
    <th>Task</th>
    <th>iLQG</th>
    <th>DDPG (Average)</th>
    <th>DDPG (Best)</th>
  </tr>
  <tr>
    <td>Cheetah</td>
    <td>1.000</td>
    <td>0.903</td>
    <td>1.206</td>
  </tr>
  <tr>
    <td>HardCheetah</td>
    <td>1.000</td>
    <td>1.311</td>
    <td>1.990</td>
  </tr>
  <tr>
    <td>Walker2d (Biped)</td>
    <td>1.000</td>
    <td>0.705</td>
    <td>1.573</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 1. DDPG returns (cumulative rewards) and iterative Linear Quadratic Gaussian (iLQG), a model-based algorithm normalized relative to the iLQG baseline. Cheetah maximizes forward velocity, HardCheetah performs the same task without stabilizing joint stiffness, and Walker2d maximizes forward velocity while requiring bipedal balance. Adapted from [8].</em>
</p>

## Model-Based RL

Model-based RL explicitly utilizes a model of the environment, which can either be provided or learned [6].

### Provided the Model
Provided models give the agent a predefined representation of the environment dynamics. For example, rigid-body simulations use physical parameters such as mass, friction, and contact stiffness to predict robot motion and ground interactions from the current state and action [4].
Differentiable simulation allows the algorithm to compute how changes in policy parameters affect future states and rewards through the known dynamics [4].

### Learning the Model

Learned models predict the outcomes of actions and generate synthetic experiences without requiring additional environmental interactions. This synthetic data can supplement non-synthetic data [9].

Yang et al. investigated proportions of previously collected and synthetic experiences in offline RL, where policies are trained using fixed datasets rather than additional environment interactions for simulated bipedal locomotion. Figure 5 shows that combining both yielded the highest normalized return. The authors suggest synthetic experiences can better represent current policy behavior, depending on model quality [10].

<p align="center">
  <img width="650" alt="Effect of synthetic training data on locomotion performance" src="https://github.com/user-attachments/assets/caa241dc-b533-41d4-9733-86f44fe2deeb" />
</p>
<p align="center">
  <em>Figure 5. Effect of the proportion of synthetic training data on normalized return in the Walker2d bipedal locomotion task. Error bars represent one standard deviation. Data from [10].</em>
</p>


### Provided vs. Learned Models

Provided models incorporate prior physical knowledge but may omit complex dynamics that learned models can capture [11]. However, inaccurate models introduce model bias, or errors in policy optimization arising from discrepancies between modeled and actual dynamics [12]. Table 2 summarizes the trade-offs between the two approaches.

## Model-Free vs. Model-Based 

<div align="center">
<table>
  <tr>
    <th>Characteristic</th>
    <th>Model-Free RL</th>
    <th>Model-Based RL</th>
  </tr>
  <tr>
    <td>Environment model</td>
    <td>Not explicitly used</td>
    <td>Provided or learned</td>
  </tr>
  <tr>
    <td>Sample efficiency</td>
    <td>Generally lower</td>
    <td>Generally higher</td>
  </tr>
  <tr>
    <td>Model bias</td>
    <td>No explicit bias</td>
    <td>Sensitive to model inaccuracies</td>
  </tr>
  <tr>
    <td>Implementation</td>
    <td>Generally simpler</td>
    <td>Requires a model</td>
  </tr>
  <tr>
    <td>Locomotion training</td>
    <td>Parallel simulation</td>
    <td>Synthetic data, planning</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 2. Comparison of model-free and model-based reinforcement learning. Adapted from [4], [6], [12], and [13].</em>
</p>

GPU-accelerated simulators such as NVIDIA Isaac Sim and MuJoCo XLA (MJX) reduce the cost of collecting experiences, contributing to the popularity of model-free RL in legged locomotion despite model-free RL being generally less sample-efficient [4].

## Training Design Choices

Beyond algorithm selection, locomotion robustness and generalizability depend on reward design and simulation training.

### Reward Shaping

Manual reward shaping uses domain knowledge to define reward components and their relative importance [4]. Table 3 lists common reward quantities in legged locomotion.

<div align="center">
<table>
  <tr>
    <th>Category</th>
    <th>Reward Quantity</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td rowspan="5">Body motion</td>
    <td>Horizontal velocity error</td>
    <td>Track walking velocity</td>
  </tr>
  <tr>
    <td>Yaw rate error</td>
    <td>Track turning velocity</td>
  </tr>
  <tr>
    <td>Base vertical velocity</td>
    <td>Discourage excessive vertical motion</td>
  </tr>
  <tr>
    <td>Roll and pitch rate</td>
    <td>Discourage excessive body rotation</td>
  </tr>
  <tr>
    <td>z-axis deviation</td>
    <td>Maintain an upright posture</td>
  </tr>
  <tr>
    <td rowspan="4">Joint motion</td>
    <td>Joint velocities</td>
    <td>Discourage excessive joint speeds</td>
  </tr>
  <tr>
    <td>Joint accelerations</td>
    <td>Discourage abrupt joint movements</td>
  </tr>
  <tr>
    <td>Joint torques</td>
    <td>Discourage excessive actuator effort</td>
  </tr>
  <tr>
    <td>Joint mechanical power</td>
    <td>Encourage energy efficiency</td>
  </tr>
  <tr>
    <td rowspan="2">Control actions</td>
    <td>Action rate</td>
    <td>Discourage abrupt changes in motor commands</td>
  </tr>
  <tr>
    <td>Action smoothness</td>
    <td>Encourage smooth motor commands</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 3. Frequently used physical quantities used in reward shaping for legged locomotion and their intended purposes. Adapted from [4].</em>
</p>

The weights determine the relative importance of each objective [4]. However, manual reward shaping can require extensive tuning, and poorly designed rewards can encourage unintended behaviors or impair training performance [14].

### Sim-to-Real Transfer

The reality gap refers to discrepancies between simulation and reality. A robot that walks successfully in simulation may struggle physically due to modeling inaccuracies and unpredictable interactions [4].

Domain randomization varies simulation parameters, such as friction, sensor noise, and robot mass. Exposure to these variations encourages the robot to learn behaviors that remain effective under uncertain conditions [4].

System identification constructs or refines a dynamics model using physical measurements. For example, actuator modeling accounts for control latency and discrepancies between commanded and actual motor torques, which simplified simulations may neglect [4]. Tan et al. measured locomotion controller delays of 15–19 ms on the Minitaur quadruped [15].

# Training a Unitree Go2 to Walk

Consider a locomotion policy developed for a Unitree Go2 equipped with a resting PiPER-H robotic arm. The objective is to track commanded linear and angular velocities while maintaining a desired body orientation. Table 4 provides more specific training details.

<div align="center">
<table>
  <tr>
    <th>Parameter</th>
    <th>Implementation</th>
  </tr>
  <tr>
    <td>RL algorithm</td>
    <td>Proximal Policy Optimization (PPO)</td>
  </tr>
  <tr>
    <td>Observation space</td>
    <td>63-dimensional vector:<br>
        Body angular velocity, gravity direction,<br>
        velocity commands, joint positions and velocities,<br>
        previous actions, commanded pitch and roll</td>
  </tr>
  <tr>
    <td>Action space</td>
    <td>12 joint-position targets</td>
  </tr>
  <tr>
    <td>Policy architecture</td>
    <td>Multilayer perceptron (MLP)<br>
        Hidden layers: 512, 256, 128 neurons</td>
  </tr>
  <tr>
    <td>Training environment</td>
    <td>NVIDIA Isaac Lab</td>
  </tr>
  <tr>
    <td>Parallel environments</td>
    <td>4,096</td>
  </tr>
  <tr>
    <td>Terrain</td>
    <td>Flat ground, rough terrain,<br>
        slopes, boxes, and stairs</td>
  </tr>
  <tr>
    <td>Training duration</td>
    <td>10,000 iterations<br>
        3 hours and 40 minutes</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 4. Training configuration for the PPO-based locomotion policy of a Unitree Go2 equipped with a fixed robotic arm.</em>
</p>

Proportional-derivative (PD) controllers convert joint-position targets into motor torques based on position errors and joint velocities [4]. During training, the critic, a neural network which estimates expected returns, receives privileged information (additional information unavailable to the deployed policy), such as ground-truth body linear velocity.

## Training Design Choices

The reward function is a weighted sum of individual reward components:

$$
r_t = \sum_{i=1}^{N} w_i r_{i,t}
$$

where $w_i$ is the weight assigned to the reward component $r_{i,t}$ at timestep $t$. This implementation penalizes deviations from commanded body orientations, enabling the robot to adjust its pitch and roll while maintaining stable locomotion. Table 5 lists the physical quantities used for reward shaping.

<div align="center">
<table>
  <tr>
    <th>Reward Component</th>
    <th>Weight</th>
    <th>Purpose</th>
  </tr>
  <tr>
    <td>Linear velocity tracking</td>
    <td align="center">+2.0</td>
    <td>Track walking velocity</td>
  </tr>
  <tr>
    <td>Angular velocity tracking</td>
    <td align="center">+1.5</td>
    <td>Track turning velocity</td>
  </tr>
  <tr>
    <td>Feet air time</td>
    <td align="center">+0.25</td>
    <td>Encourage stepping</td>
  </tr>
  <tr>
    <td>Trot gait</td>
    <td align="center">+0.5</td>
    <td>Coordinated diagonal stepping</td>
  </tr>
  <tr>
    <td>Body orientation tracking</td>
    <td align="center">−5.0</td>
    <td>Track pitch and roll</td>
  </tr>
  <tr>
    <td>Standing still</td>
    <td align="center">−2.0</td>
    <td>Discourage movement when stationary and level</td>
  </tr>
  <tr>
    <td>Hip position deviation</td>
    <td align="center">−0.2</td>
    <td>Maintain desired hip stance</td>
  </tr>
  <tr>
    <td>Torque margin</td>
    <td align="center">−50.0</td>
    <td>Penalize torque exceeding 80% of motor limits</td>
  </tr>
  <tr>
    <td>Thigh contact</td>
    <td align="center">−1.0</td>
    <td>Penalize undesirable ground contact</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 5. Reward components, corresponding weights, and intended objectives for the PPO-based locomotion policy.</em>
</p>

Domain randomization varies friction, motor strength, mass distribution, and center-of-mass location. Motor command delays and external disturbances are also introduced.

## Results

Table 6 summarizes the final tracking performance and Video 1 demonstrates the resulting locomotion policy.

<div align="center">
<table>
  <tr>
    <th>Tracking Error</th>
    <th>Result</th>
  </tr>
  <tr>
    <td>Linear velocity</td>
    <td align="center">0.17 m/s</td>
  </tr>
  <tr>
    <td>Angular velocity</td>
    <td align="center">0.22 rad/s</td>
  </tr>
  <tr>
    <td>Body orientation</td>
    <td align="center">0.14 rad (8.0°)</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 6. Final locomotion tracking errors.</em>
</p>

https://github.com/user-attachments/assets/0c4b9716-22c8-4b75-af3f-18bf7cc771bd

<p align="center">
  <em>Video 1. PPO-trained Go2 locomotion in simulation.</em>
</p>


The simulated robot maintained balance for the full episode without falling. However, tracking errors remained, particularly in roll, highlighting the importance of training design choices such as reward shaping and observation-space design.

# Future of Reinforcement Learning for Legged Locomotion

Coordinating locomotion and manipulation (loco-manipulation) remains an open problem for general-purpose robots. Current demonstrations primarily address simple scenarios, even on quadrupeds. Performing complex tasks over extended periods remains a major research direction [4].

Beyond performance, legged robots must avoid harming themselves, their surroundings, or people. RL safety approaches use soft constraints that penalize undesirable actions and hard constraints that strictly limit behavior. Hybrid approaches combine RL with control-theoretic safety filters [14].

# Conclusion 

Reinforcement learning offers a flexible approach to developing limbed locomotion policies. Our discussion of RL is by no means comprehensive but hopefully can provide a valuable perspective on the state of RL, training design, and sim-to-real-transfer in the present day and what to expect in the future development of safe, efficient, and practical legged systems.

# References

# References

[1] D. E. Béchard, “A robot ran a half marathon faster than a human. Here’s why folding laundry is still harder,” *Scientific American*, Apr. 22, 2026. [Online]. Available: https://www.scientificamerican.com/article/a-humanoid-robot-beat-the-human-half-marathon-record-at-a-beijing-race-but-what-did-it-actually-prove/

[2] A. Yousefi, Z. Betta, C. T. Recchiuto, and A. Sgorbissa, “Slope-constrained global path planning for quadruped robots,” *Intelligent Service Robotics*, vol. 19, Art. no. 34, 2026. https://doi.org/10.1007/s11370-026-00696-4

[3] Y. Gu et al., “Evolution of humanoid locomotion control,” *Science Robotics*, vol. 11, no. 117, Art. no. ead3973, Aug. 2026. https://doi.org/10.1126/scirobotics.aed3973

[4] S. Ha, J. Lee, M. van de Panne, Z. Xie, W. Yu, and M. Khadiv, “Learning-based legged locomotion: State of the art and future perspectives,” *The International Journal of Robotics Research*, vol. 44, no. 8, pp. 1396–1427, 2025. https://doi.org/10.1177/02783649241312698

[5] T. Li, R. Meagher, and W. Davis, “An introduction to reinforcement learning with AWS RoboMaker,” *AWS Machine Learning Blog*, Apr. 24, 2019. [Online]. Available: https://aws.amazon.com/blogs/machine-learning/an-introduction-to-reinforcement-learning-with-aws-robomaker/

[6] OpenAI, “Part 2: Kinds of RL algorithms,” *Spinning Up in Deep RL*. Accessed: Dec. 11, 2026. [Online]. Available: https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html

[7] J. Schulman, F. Wolski, P. Dhariwal, A. Radford, and O. Klimov, “Proximal policy optimization algorithms,” arXiv:1707.06347, 2017. https://arxiv.org/abs/1707.06347

[8] T. P. Lillicrap et al., “Continuous control with deep reinforcement learning,” in *Proc. International Conference on Learning Representations (ICLR)*, 2016. https://arxiv.org/abs/1509.02971

[9] M. Janner, J. Fu, M. Zhang, and S. Levine, “When to trust your model: Model-based policy optimization,” in *Advances in Neural Information Processing Systems (NeurIPS)*, vol. 32, pp. 12498–12509, 2019. https://arxiv.org/abs/1906.08253

[10] S. Yang, Y. Feng, S. Zhang, and M. Zhou, “Regularizing a model-based policy stationary distribution to stabilize offline reinforcement learning,” in *Proc. 39th International Conference on Machine Learning (ICML)*, vol. 162, pp. 24980–25006, 2022. https://proceedings.mlr.press/v162/yang22b.html

[11] T. Lee, J. Kwon, P. M. Wensing, and F. C. Park, “Robot model identification and learning: A modern perspective,” *Annual Review of Control, Robotics, and Autonomous Systems*, vol. 7, pp. 311–334, 2024. https://doi.org/10.1146/annurev-control-061523-102310

[12] M. P. Deisenroth and C. E. Rasmussen, “Reducing model bias in reinforcement learning,” 2010. [Online]. Available: https://aiweb.cs.washington.edu/research/projects/aiweb/media/papers/tmpYglIW4.pdf

[13] T. M. Moerland, J. Broekens, A. Plaat, and C. M. Jonker, “Model-based reinforcement learning: A survey,” *Foundations and Trends in Machine Learning*, vol. 16, no. 1, pp. 1–118, 2023. https://arxiv.org/html/2006.16712

[14] L. Bao, J. Humphreys, T. Peng, and C. Zhou, “Deep reinforcement learning for robotic bipedal locomotion: A brief survey,” *Artificial Intelligence Review*, vol. 59, Art. no. 38, 2026. https://doi.org/10.1007/s10462-025-11451-z

[15] J. Tan et al., “Sim-to-real: Learning agile locomotion for quadruped robots,” in *Proc. Robotics: Science and Systems (RSS)*, 2018. https://arxiv.org/abs/1804.10332

