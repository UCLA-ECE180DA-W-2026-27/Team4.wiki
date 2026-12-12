# Introduction

Animals have developed diverse forms of locomotion that enable them to navigate complex and unstructured environments. Unlike wheels, limbs allow for selective contact with the ground, enabling traversal over obstacles, stairs, and uneven terrain. Replicating these capabilities in robotic systems could expand the range of environments in which autonomous machines can operate.

However, achieving locomotion in legged systems presents a substantial engineering challenge, as they must coordinate multiple joints, maintain balance, and adapt to constantly changing interactions with their surroundings. Despite recent advances, such as HONOR's humanoid robot Lightning breaking the half-marathon human record, these humanoid milestones often occur in relatively structured environments [scientific american]. Even commercial quadrupedal robots such as Boston Dynamics’ Spot struggle in rocky terrain [yousefi]. Achieving reliable and autonomous locomotion across diverse and dynamic environments remains a significant hurdle.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/f7dfbee6-6b59-46cf-adf4-a318ad6432a3"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 1: HONOR Robotics D1 crossing the finish line at the 2026 Beijing E-Town Humanoid Robot Half-Marathon, breaking the human half-marathon world record. From [scientific american]</em>
</p>

Reinforcement learning (RL) has emerged as a powerful tool for developing robust and adaptable locomotion policies. This article examines the architectures and training design choices of modern RL-based locomotion systems.

# Reinforcement Learning

## Background

A reinforcement learning algorithm allows a legged robot to learn through trial and error by interacting with its environment [gu]. The robot selects actions from its action space, the set of possible commands it can execute, such as joint-position or motor-torque commands. Afterwards, the robot receives a reward, a quantity that evaluates its behavior based on objectives such as tracking commanded velocities, minimizing energy consumption, and maintaining a desired body orientation [ha]. The goal is to maximize the expected cumulative discounted reward, defined as the sum of rewards over time with higher weight on immediate rewards [gu].

<p align="center">
  <img width="450" alt="RL diagram" src="https://github.com/user-attachments/assets/162b1fd6-a2fe-4751-8c67-a35f6fc324f8" />
</p>
<p align="center">
  <em>Figure 2. Reinforcement learning control loop for legged locomotion. Adapted from [aws] and [ha].</em>
</p>
We can state the problem as a partially observable Markov decision process (POMDP). In a Markov decision process, the next state and reward depend only on the current state and action. A POMDP accounts for the fact that the robot relies on partial, imperfect observations of its environment to obtain a state [ha].

Formally, the aim is to find the policy pi that maximizes the objective function:

$$ \max_{\pi} J(\pi) = \mathbb{E}_{\tau \sim p_{\tau}(\cdot \mid \pi)} \left[\sum_{t=0}^{\infty} \gamma^t r(s_t,a_t)\right] \qquad$$

where the right side is the expected cumulative reward based on trajectories $\tau$, a sequence of observations, actions, and rewards generated as the robot executes its policy, sampled from a distribution of all possible trajectories given a policy. The $r(s, a)$ is the reward function, $s_t$ is the state at time $t$, $a_t$ is the action at time $t$, and $\gamma$ is the discount. The discount tells us how much future rewards matter compared to the immediate reward [gu].

There are two main types of RL algorithms, model-free and model-based RL. The next sections will talk about what they are and their pros and cons [openai].

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/c21f1438-f380-4366-bc47-021794c6872b"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 3: Tree diagram of Model-Free and Model-based RL algorithms. From [openai]</em>
</p>

## Model-Free RL

When an RL algorithm is model-free, the robot does not have a model of the environment. The model should contain both a state transition, which describes how an action changed the environment’s state, and a reward function. Two major approaches are policy optimization and Q-learning [openai].

### Policy Optimization

Policy optimization directly updates the policy to maximize expected cumulative discounted reward. Since we are directly optimizing the policy, many policy optimization algorithms are on-policy, meaning that they only learn from trajectories collected using the current policy [openai]. Proximal policy optimization (PPO) maximizes a surrogate objective function, an alternative objective function that approximates the original performance objective. PPO also employs clipping to impose mathematical constraints on excessively large policy updates for greater training stability [ppo]. 

The original PPO paper demonstrated that clipping improved performance when a simulated humanoid was tasked to run and steer towards a changing target while undergoing external disturbances [ppo]. PPO has become popular because of its reliable convergence and adaptability to different neural network architectures [ha].

<p align="center">
  <img width="1200" alt="PPO humanoid locomotion" src="https://github.com/user-attachments/assets/4c24b654-08ad-4e24-a657-7c42e3357cdb" />
</p>
<p align="center">
  <em>Figure 4. Simulated humanoid locomotion using a policy trained with PPO. From [ppo].</em>
</p>

### Q-Learning

Q-learning employs a Q-function, which predicts the expected cumulative discounted reward by taking a specific action in a specific state. The policy is indirectly obtained by selecting the action that maximizes the Q-function [openai].

Because of the indirect nature of obtaining a policy, Q-learning can be done off-policy, meaning that optimization can utilize experiences collected by previous policies. However, selecting an action requires taking the argmax of the Q-function, which returns the action that maximizes its value. Since most robot action spaces are continuous, there are infinitely many possible actions, making maximization computationally challenging [openai].

### Policy Optimization vs. Q-Learning
While policy optimization generally offers greater stability and confidence in policy quality through direct optimization, Q-learning can achieve greater sample efficiency, or learning effectiveness per unit of experience by reusing experiences [openai].

Since Q-learning is limited by the continuous action space, if greater sample efficiency is desired, a common technique is to combine the aspect of policy optimization and Q-learning. For example, Deep Deterministic Policy Gradient (DDPG) learns both a policy and a Q-function and replaces the argmax of the Q-function with another neural network for the maximization [ddpg].

The original DDPG paper demonstrated its applicability to legged locomotion by training a simulated biped to head forward as quickly as possible with a six-dimensional action space. Discretizing each of the possible commands into just five values would result in over 10,000 candidate combinations. By directly generating continuous actions and reusing previous trajectories, DDPG learns without discretizing the action space, achieving performances on par or exceeding that of a model-based planning algorithm [ddpg].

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
  <em>Table 1. Normalized returns of DDPG and iterative Linear Quadratic Gaussian (iLQG), a model-based planning algorithm that uses known system dynamics to optimize actions. Cheetah maximizes forward velocity, HardCheetah performs the same task without stabilizing joint stiffness, and Walker2d maximizes forward velocity while maintaining bipedal balance. Returns are normalized relative to iLQG. DDPG results use low-dimensional observations across five runs. Adapted from [ddpg].</em>
</p>

## Model-Based RL

Model-based RL explicitly utilizes a model of the environment, which can either be provided or learned [openai].

### Provided the Model

A model is “provided” when the agent is given a predefined representation of the environment's dynamics. Rigid-body dynamics is one example, where interactions with the ground are described using physical parameters such as robot mass, friction coefficients, and contact stiffness. This allows the robot to predict the resulting state of the robot given its current state and action [ha].

One approach to utilizing a provided model is differentiable simulation, which allows the algorithm to determine how changes in policy parameters affect future states and rewards through the known dynamics of the system [ha].

### Learning the Model

Learned models predict the outcomes of actions and generate synthetic experiences without requiring additional interactions with the environment. This synthetic data can be used in tandem with non-synthetic data [janner].

Yang et al. investigated different proportions of actual and synthetic experiences in simulated bipedal locomotion. They illustrated that combining the two types of experiences can yield the greatest normalized return even when compared to solely using real experiences, suggesting that synthetic experiences can improve policy performance beyond their potential benefits to sample efficiency. This may be because synthetic experience can sometimes better represent the behavior of the current policy depending on their relative quality [yang].

<p align="center">
  <img width="650" alt="Effect of synthetic training data on locomotion performance" src="https://github.com/user-attachments/assets/caa241dc-b533-41d4-9733-86f44fe2deeb" />
</p>
<p align="center">
  <em>Figure 5. Effect of the proportion of synthetic training data on normalized return in the Walker2d bipedal locomotion task. Error bars represent one standard deviation. Data from [yang].</em>
</p>


### Provided vs. Learned Models

While provided models typically offer relatively accurate prior physical knowledge, they can miss dynamical properties of the environment that learned models [lee]. However, learned models have model bias, or errors introduced into policy optimization due to an inaccurate approximation of the environment dynamics [Deisenroth and Rasmussen]. Lastly, learned models can be more sample-efficient given that they have synthetic data [moerland].

## Model-Free vs. Model-Based 

A model grants the ability to predict the future and act accordingly. However, model inaccuracies can negatively affect policy performance. Model-free methods are typically less sample efficient but are offset by parallel simulation in environments such as NVIDIA Isaac Sim and MuJoCo XLA (MJX), simpler to program, and easier to modify. Consequently, model-free RL is often preferred [ha].

## Training Design Choices

Beyond the RL structure, robustness and generalizability in locomotion are also dependent on aspects such as whether the objectives are designed correctly and how training is performed in simulation.

### Reward Shaping

Manual reward shaping involves applying domain knowledge to define reward components and their relative importance [ha]. Table 2 provides a selection of common parameters utilized for designing rewards.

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
    <td>Track commanded walking velocity</td>
  </tr>
  <tr>
    <td>Yaw rate error</td>
    <td>Track commanded turning velocity</td>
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
    <td>Maintain an upright body orientation</td>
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
    <td>Encourage smooth changes in motor commands</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 2. Frequently used physical quantities used in reward shaping for legged locomotion and their intended purposes. Adapted from [ha].</em>
</p>

The relative weights assigned to these components determine the importance of each objective. However, reward shaping can be costly and unstable, while poorly designed rewards can encourage unintended behaviors or negatively affect training performance [bao].

### Sim-to-Real Transfer

The reality gap describes discrepancies between simulation and the physical world. A robot that walks successfully in simulation may struggle in reality because of modeling inaccuracies and unpredictable physical interactions [ha].

One common method is domain randomization, where we randomize the physical characteristics of the robot or the environment, such as sensor noise, environmental alterations, and contact forces. Exposure to these variations encourages the robot to learn behaviors that remain effective under uncertain conditions [ha].

Another approach is system identification, which constructs or refines a dynamics model using measurements from the physical system. For example, actuator modeling can account for control latency and discrepancies between commanded and actual motor torques. This is often because a motor can produce a commanded torque and perfect immediately in simulation [ha], while real motors have a delay (up to tens of milliseconds) and apply inexact torques [tan].

# Training a Unitree Go2 to Walk

Consider a locomotion policy developed for a Unitree Go2 quadrupedal robot equipped with a resting PiPER-H robotic arm simulated in Isaac Lab. The objective is to train the robot to track commanded linear and angular velocities while maintaining a desired body orientation. Table 3 provides more specific training details.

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
    <td>12 continuous joint-position targets</td>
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
        Approximately 3 hours and 40 minutes</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 3. Training configuration for the PPO-based locomotion policy of a Unitree Go2 equipped with a fixed robotic arm.</em>
</p>

Proportional-derivative (PD) controllers convert desired joint positions into motor torques based on joint-position errors and velocities [ha]. The critic receives privileged information, including body linear velocity and terrain height measurements.

## Training Design Choices

The reward function is a weighted sum of components that encourage velocity tracking, coordinated stepping, and stable locomotion while penalizing undesirable behaviors. Unlike conventional locomotion policies that encourage an upright posture, this implementation penalizes deviations from commanded body orientations.

The reward function is a weighted sum of individual reward components:

$$
r_t = \sum_{i=1}^{N} w_i r_{i,t}
$$

where $w_i$ is the weight assigned to reward component $r_{i,t}$ at timestep $t$. Table 4 lists the physical quantities used for reward shaping.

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
    <td>Track commanded walking velocity</td>
  </tr>
  <tr>
    <td>Angular velocity tracking</td>
    <td align="center">+1.5</td>
    <td>Track commanded turning velocity</td>
  </tr>
  <tr>
    <td>Feet air time</td>
    <td align="center">+0.25</td>
    <td>Encourage stepping</td>
  </tr>
  <tr>
    <td>Trot gait</td>
    <td align="center">+0.5</td>
    <td>Encourage coordinated diagonal stepping</td>
  </tr>
  <tr>
    <td>Body orientation tracking</td>
    <td align="center">−5.0</td>
    <td>Minimize pitch and roll tracking error</td>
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
  <em>Table 4. Reward components, corresponding weights, and intended objectives for the PPO-based locomotion policy.</em>
</p>

Domain randomization is applied to friction coefficients, motor strength, mass distribution, and center-of-mass location. Motor command delays and external disturbances are also introduced during training.

## Results

<div align="center">
<table>
  <tr>
    <th>Performance Metric</th>
    <th>Result</th>
  </tr>
  <tr>
    <td>Linear velocity tracking error</td>
    <td align="center">0.17 m/s</td>
  </tr>
  <tr>
    <td>Angular velocity tracking error</td>
    <td align="center">0.22 rad/s</td>
  </tr>
  <tr>
    <td>Body orientation tracking error</td>
    <td align="center">0.14 rad (8.0°)</td>
  </tr>
</table>
</div>

<p align="center">
  <em>Table 5. Tracking performance of the PPO-based locomotion policy at the end of training.</em>
</p>

https://github.com/user-attachments/assets/0c4b9716-22c8-4b75-af3f-18bf7cc771bd

<p align="center">
  <em>Video 1. Simulated locomotion using the trained PPO policy.</em>
</p>


By the end of training, the simulated robot maintained balance for the full episode duration without falling. However, despite achieving stable locomotion, the policy exhibited residual tracking errors, particularly with roll tracking. This highlights the importance of training design choices such as reward shaping and observation-space design.

# Future of Reinforcement Learning for Humanoid Locomotion

## Mobile Manipulation

Locomotion and manipulation are essential capabilities for general-purpose robots. Coordinating these capabilities, known as loco-manipulation, remains an open research problem. Currently, research has demonstrated success primarily in relatively simple scenarios, even on quadrupedal platforms. As a result, limbed mobile manipulation for difficult tasks over extended periods is a major research direction [ha].

## Safety

Beyond having high performance, legged robots need to be safe. Robots should not collide with themselves or their surroundings at the risk of causing damage or harm to themselves, others, or property. Recent strategies toward improving safety in RL impose soft constraints that punish non-beneficial actions but do not prohibit them, while hard constraints define the absolute boundary for the robot’s behavior. Some others take a hybrid approach, combining RL algorithms with safety filters founded upon control-theoretic techniques [bao].

# Conclusion 

Reinforcement learning is a powerful tool in the repertoire of robotics engineers. Our discussion of RL is by no means comprehensive but hopefully can provide a valuable perspective on the state of RL in the present day and what to look forward to in the future development of safe, efficient, and practical legged systems.

# References
# References

1. Scientific American — https://www.scientificamerican.com/article/a-humanoid-robot-beat-the-human-half-marathon-record-at-a-beijing-race-but-what-did-it-actually-prove/

2. Yousefi et al. — https://doi.org/10.1007/s11370-026-00696-4

3. Gu et al. — https://doi.org/10.1126/scirobotics.aed3973

4. Ha et al. — https://doi.org/10.1177/02783649241312698

5. Amazon Web Services — https://aws.amazon.com/blogs/machine-learning/an-introduction-to-reinforcement-learning-with-aws-robomaker/

6. OpenAI — https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html

7. Schulman et al. (PPO) — https://arxiv.org/abs/1707.06347

8. Lillicrap et al. (DDPG) — https://arxiv.org/abs/1509.02971

9. Janner et al. — https://arxiv.org/abs/1906.08253

10. Yang et al. — https://proceedings.mlr.press/v162/yang22b.html

11. Lee et al. — https://doi.org/10.1146/annurev-control-061523-102310

12. Deisenroth and Rasmussen — https://aiweb.cs.washington.edu/research/projects/aiweb/media/papers/tmpYglIW4.pdf

13. Moerland et al. — https://arxiv.org/html/2006.16712

14. Bao et al. — https://doi.org/10.1007/s10462-025-11451-z

15. Tan et al. — https://arxiv.org/abs/1804.10332


