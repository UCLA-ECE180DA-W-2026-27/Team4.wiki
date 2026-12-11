# Introduction

Animals have developed diverse forms of locomotion that enable them to navigate complex and unstructured environments. Unlike wheels, limbs allow for selective contact with the ground, enabling traversal over obstacles, stairs, and uneven terrain. Replicating these capabilities in robotic systems could expand the range of environments in which autonomous machines can operate.

However, achieving locomotion in legged systems presents a substantial engineering challenge, as they must coordinate multiple joints, maintain balance, and adapt to constantly changing interactions with their surroundings. Despite recent advances, such as HONOR's humanoid robot Lightning breaking the half-marathon human record, these humanoid milestones often occur in relatively structured environments. Even commercial quadrupedal robots such as Boston Dynamics’ Spot struggle in rugged terrain. Achieving reliable and autonomous locomotion across diverse and dynamic environments remains a significant hurdle.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/f7dfbee6-6b59-46cf-adf4-a318ad6432a3"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 1: HONOR Robotics D1 crossing the finish line at the 2026 Beijing E-Town Humanoid Robot Half-Marathon, breaking the human half-marathon world record.</em>
</p>

Reinforcement learning (RL) has emerged as a powerful tool for developing robust and adaptable locomotion policies. This article examines the architectures and training design choices of modern RL-based locomotion systems.

# Reinforcement Learning

## Background

A reinforcement learning algorithm allows a legged robot to learn through trial and error by interacting with its environment. The robot selects actions from its action space, the set of possible commands it can execute, such as joint-position or motor-torque commands. Afterwards, the robot receives a reward, a quantity that evaluates its behavior based on objectives such as tracking commanded velocities, minimizing energy consumption, and maintaining a desired body orientation. The goal is to maximize the expected cumulative discounted reward, defined as the sum of rewards over time with higher weight on immediate rewards.

We can state the problem as a partially observable Markov decision process (POMDP). In a Markov decision process, the next state and reward depend only on the current state and action. A POMDP accounts for the fact that the robot relies on partial, imperfect observations of its environment to obtain a state.

Formally, the aim is to find the policy pi that maximizes the objective function:

$$ \max_{\pi} J(\pi) = \mathbb{E}_{\tau \sim p_{\tau}(\cdot \mid \pi)} \left[\sum_{t=0}^{\infty} \gamma^t r(s_t,a_t)\right] \qquad$$

where the right side is the expected cumulative reward based on trajectories $\tau$ sampled from a distribution of all possible trajectories given a policy. The $r(s, a)$ is the reward function, $s_t$ is the state at time $t$, $a_t$ is the action at time $t$, and $\gamma$ is the discount. The discount tells us how much future rewards matter compared to the immediate reward.

Deep reinforcement learning (DRL) specifically uses neural networks as function approximators and will be the focus of our discussion from here on out. When we refer to RL, assume that we mean DRL.

There are two main types of RL algorithms, model-free and model-based RL. The next sections will talk about what they are and their pros and cons.

<p align="center">
  <img
    src="https://github.com/user-attachments/assets/c21f1438-f380-4366-bc47-021794c6872b"
    alt="Image"
    width="738"
    height="414"
  />
</p>

<p align="center">
  <em>Figure 2: Tree diagram of Model-Free and Model-based RL algorithms.</em>
</p>

## Model-Free RL

When an RL algorithm is model-free, the robot does not have a model of the environment. The model should contain both a state transition, which describes how an action changed the environment’s state, and a reward function. Two major approaches are policy optimization and Q-learning.

### Policy Optimization

Policy optimization directly updates the policy to maximize expected cumulative discounted reward. Since we are directly optimizing the policy, many policy optimization algorithms are on-policy, meaning that they only learn from trajectories collected using the current policy. Proximal policy optimization (PPO) maximizes a surrogate objective function, an alternative objective function that approximates the original performance objective. PPO also employs clipping to impose mathematical constraints on excessively large policy updates for greater training stability. 

The original PPO paper demonstrated that clipping improved performance when a simulated humanoid was tasked to run and steer towards a changing target while undergoing external disturbances. PPO has become popular because of its reliable convergence and adaptability to different neural network architectures.

### Q-Learning

Q-learning employs a Q-function, which predicts the expected cumulative discounted reward by taking a specific action in a specific state. The policy is indirectly obtained by selecting the action that maximizes the Q-function.

Because of the indirect nature of obtaining a policy, Q-learning can be done off-policy, meaning that optimization can utilize experiences collected by previous policies. However, selecting an action requires taking the argmax of the Q-function, which returns the action that maximizes its value. Since most robot action spaces are continuous, there are infinitely many possible actions, making maximization computationally challenging.

### Policy Optimization vs. Q-Learning
While policy optimization generally offers greater stability and confidence in policy quality through direct optimization, Q-learning can achieve greater sample efficiency, or learning effectiveness per unit of experience by reusing experiences.

Since Q-learning is limited by the continuous action space, if greater sample efficiency is desired, a common technique is to combine the aspect of policy optimization and Q-learning. For example, Deep Deterministic Policy Gradient (DDPG) learns both a policy and a Q-function and replaces the argmax of the Q-function with another neural network for the maximization.

The original DDPG paper demonstrated its applicability to legged locomotion by training a simulated biped to head forward as quickly as possible with a six-dimensional action space. Discretizing each of the possible commands into just five values would result in over 10,000 candidate combinations. By directly generating continuous actions and reusing previous trajectories, DDPG learns without discretizing the action space, achieving performance exceeding that of a model-based planning algorithm.

## Model-Based RL

Model-based RL explicitly utilizes a model of the environment, which can either be provided or learned.

### Provided the Model

A model is “provided” when the agent is given a predefined representation of the environment's dynamics. Rigid-body dynamics is one example, where interactions with the ground are described using physical parameters such as robot mass, friction coefficients, and contact stiffness. This allows the robot to predict the resulting state of the robot given its current state and action [X].
One approach to utilizing a provided model is differentiable simulation, which allows the algorithm to determine how changes in policy parameters affect future states and rewards through the known dynamics of the system.

### Learning the Model

Learned models predict the outcomes of actions and generate synthetic experiences without requiring additional interactions with the environment. This synthetic data can be used in tandem with non-synthetic data.

Yang et al. investigated different proportions of actual and synthetic experiences in simulated bipedal locomotion. They illustrated that combining the two types of experiences can yield the greatest normalized return even when compared to solely using real experiences, suggesting that synthetic experiences can improve policy performance beyond their potential benefits to sample efficiency. This may be because synthetic experience can sometimes better represent the behavior of the current policy depending on their relative quality [X].

### Provided vs. Learned Models

While provided models typically offer relatively accurate prior physical knowledge, they can miss dynamical properties of the environment that learned models. However, learned models have model bias, or errors introduced into policy optimization due to an inaccurate approximation of the environment dynamics. Lastly, learned models can be more sample-efficient given that they have synthetic data.

## Model-Free vs. Model-Based 

A model grants the ability to predict the future and act accordingly. However, model inaccuracies can negatively affect policy performance. Model-free methods are typically less sample efficient but are offset by parallel simulation in environments such as NVIDIA Isaac Sim and MuJoCo XLA (MJX), simpler to program, and easier to modify. Consequently, model-free RL is often preferred.

## Training Design Choices

Beyond the RL structure, robustness and generalizability in locomotion are also dependent on aspects such as whether the objectives are designed correctly and how training is performed in simulation.

### Reward Shaping

Manual reward shaping involves applying domain knowledge to define reward components and their relative importance.

### Sim-to-Real Transfer

The reality gap describes discrepancies between simulation and the physical world. A robot that walks successfully in simulation may struggle in reality because of modeling inaccuracies and unpredictable physical interactions.

One common method is domain randomization, where we randomize the physical characteristics of the robot or the environment, such as sensor noise, environmental alterations, and contact forces. Exposure to these variations encourages the robot to learn behaviors that remain effective under uncertain conditions.

Another approach is system identification, which constructs or refines a dynamics model using measurements from the physical system. For example, actuator modeling can account for control latency and discrepancies between commanded and actual motor torques. This is often because a motor can produce a commanded torque and perfect immediately in simulation, while real motors have a delay (up to tens of milliseconds) and apply inexact torques.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e66f02dc-fd84-4cf1-ac6c-43847f27d214"
       alt="Unitree G1 humanoid in Isaac Lab on rough terrain"
       width="600" />
</p>
<p align="center">
  <em>Figure 3: Unitree G1 on uneven terrain in Isaac Lab.</em>
</p>

# A Practical Implementation

Consider a locomotion policy developed for a Unitree Go2 quadrupedal robot equipped with a resting PiPER-H robotic arm simulated in Isaac Lab. The objective is to train the robot to track commanded linear and angular velocities while maintaining a desired body orientation.

[table]

Proportional-derivative (PD) controllers convert desired joint positions into motor torques based on joint-position errors and velocities. The critic receives privileged information, including body linear velocity and terrain height measurements.

## Reward shaping

The reward function incorporates multiple objectives to encourage velocity tracking, orientation tracking, and stable locomotion.

[table]

This policy is rewarded for tracking commanded pitch and roll angles because this allows the robot to deliberately adjust its body orientation while maintaining balance.

## Domain Randomization

Domain randomization is applied to friction coefficients, motor strength, mass distribution, and center-of-mass location. Motor command delays and external disturbances are also introduced during training.

## Results

[table]

By the end of training, the simulated robot maintained balance for the full episode duration without falling. However, despite achieving stable locomotion, the policy exhibited residual tracking errors, particularly with roll tracking. This highlights the importance of training design choices such as reward shaping and observation-space design.

# Future of Reinforcement Learning for Humanoid Locomotion

## Mobile Manipulation

Locomotion and manipulation are essential capabilities for general-purpose robots. Coordinating these capabilities, known as loco-manipulation, remains an open research problem. Currently, research has demonstrated success primarily in relatively simple scenarios, even on quadrupedal platforms. As a result, limbed mobile manipulation for difficult tasks over extended periods is a major research direction.

## Safety

Beyond having high performance, legged robots need to be safe. Robots should not collide with themselves or their surroundings at the risk of causing damage or harm to themselves, others, or property. Recent strategies toward improving safety in RL impose soft constraints that punish non-beneficial actions but do not prohibit them, while hard constraints define the absolute boundary for the robot’s behavior. Some others take a hybrid approach, combining RL algorithms with safety filters founded upon control-theoretic techniques.

# Conclusion 

Reinforcement learning is a powerful tool in the repertoire of robotics engineers. Our discussion of RL is by no means comprehensive but hopefully can provide a valuable perspective on the state of RL in the present day and what to look forward to in the future development of safe, efficient, and practical legged systems.

# References
1. https://www.scientificamerican.com/article/a-humanoid-robot-beat-the-human-half-marathon-record-at-a-beijing-race-but-what-did-it-actually-prove/
2. https://www.channelnewsasia.com/business/robot-olympics-ends-humanoids-864-second-100m-nearly-second-faster-bolt-6343106
3. https://www.snexplores.org/article/easy-for-you-tough-for-a-robot-artificial-intelligence
4. https://www.wired.com/story/a-humanoid-robot-set-a-half-marathon-record-in-china/
5. science.org/doi/pdf/10.1126/scirobotics.aed3973
6. https://aws.amazon.com/what-is/reinforcement-learning/#amsc4--1r2yext
7. https://journals.sagepub.com/doi/epub/10.1177/02783649241312698
8. https://spinningup.openai.com/en/latest/spinningup/rl_intro2.html
9. https://gradientscience.org/policy_gradients_pt3
10. https://link.springer.com/article/10.1007/s10462-025-11451-z
11. https://bair.berkeley.edu/blog/2019/12/12/mbpo
12. https://arxiv.org/html/2006.16712
13. https://drl.schwinger.dev/model-based-rl/
14. https://arxiv.org/pdf/2605.06747
15. https://ieeexplore.ieee.org/document/8624943


