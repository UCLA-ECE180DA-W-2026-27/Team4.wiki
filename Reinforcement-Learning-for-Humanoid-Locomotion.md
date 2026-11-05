# Introduction

We live in an artificial world. The world around us is largely built by humans, for humans. Consequently, if we desire to engineer machines capable of navigating and functioning in environments designed for people, it follows that the anatomy of such machines be humanoid in shape. However, that’s easier said than done. 

Moravec’s paradox says that tasks that are easy for humans are often difficult for computers, and vice versa. For example, computers can outperform humans in chess and quickly compute billions of calculations, but cannot yet easily walk reliably in a physical body. There have been notable strides in terms of humanoid locomotion, including when HONOR's humanoid robot, Lightning, broke the half-marathon human record at the Beijing E-Town Half Marathon and when Tiangong Ultra broke Usain Bolt’s 100-meter record at the World Humanoid Robot Games. However, these achievements occurred in relatively structured settings. In the half-marathon, the robots had privileged information through a mapped course, while the 100-meter run only demonstrated running on flat, straight, and unobstructed ground. Achieving full autonomy in diverse and dynamic environments remains a significant challenge in the field of humanoid robotics.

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

Reinforcement learning has emerged as a powerful tool to develop robust and adaptable locomotion policies. In this article, we will analyze the developments that motivated the adoption of reinforcement learning (RL) in humanoid locomotion, the general architecture, and design choices in modern RL systems.

# Before Reinforcement Learning (Classical Control)

Before reinforcement learning, or even learning-based methods, there were the classical control methods. The basis of classical control relied on having a physical analytical model of the dynamics of the system. 

These models could be either full-order, meaning that the model encompasses both the internal and external dynamics of the robot, or reduced-order, where only the certain descriptive parameters are preserved. Due to the limitations of computation, early control methods were typically reactive with little to no planning. There are two main types of classical real-time feedback control, linear-feedback control and nonlinear-feedback control, which utilize reduced- and full-order models, respectively.

As computational power developed, control systems were able to gain predictive capabilities. The key idea of predictive control is essentially minimizing a cost function that evaluates how close a system is to achieve a set objective given the dynamics and physical constraints over a future time-window.

Despite advances in classical control methods, there are several major problems that they encounter. One is that it hinges on accurate state estimation, which introduces another degree of error. There is also the reliance of an accurate model. Reduced-order models reduce computation time, but there is information loss. On the other hand, full-order models describe the system model accurately, but are more computationally intensive and still miss features such as friction and noise. Even with advances in computation, many full-order models and even online reduced-order predictive models cannot function in real-time scenarios and can only be tested in simulation.

With that being said, classical control continues to provide a fundamental foundation for locomotion. The application of controllers such as proportional-derivative control to provide the low-level bridge to higher-level data-driven methods, the idea of optimizing a cost function, the interpretability of classical control, and hybrid methods are just some of the many cases in which classical control is still prevalent in the state-of-the-art. This is mostly outside of the scope of this article, but it illustrates how the history of controls leads into a learning-based paradigm.

# Reinforcement Learning

## Hardware-Enabled Simulation

With the invention of the graphics processing unit (GPU), computers gained the ability to execute parallelized calculations and simulations. This astronomical increase in speed and efficiency brought by GPUs allowed for the modern compute-intensive machine learning algorithms to flourish. Combined with the advances in physics simulator quality, reinforcement learning became a viable and successful approach to teaching humanoids to walk. A researcher or engineer could customize the environment and produce simulations in parallel, obtaining years worth of learning in just a couple of hours.

## Background

In layman’s terms, a reinforcement learning algorithm allows the humanoid robot to learn through trial-and-error by interacting with the environment. Depending on the actions the robot takes, the robot receives a certain reward, and its goal is to maximize this award.


We can state the problem as a partially observable Markov decision process (POMDP). A Markov decision process is a model that tells us that the reward and the next state depend only on taking a certain action in the immediate previous state. A POMDP simply tells us that we do not perfectly know the state since we can only infer that state from a partial observation about the environment.

Formally, the aim is to find the policy $pi$ that maximizes the objective function:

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

When an RL algorithm is model-free, the robot does not have a model of the environment, whether it is provided or learned. The model should contain both a state transition and reward function. Model-free RL can further be subdivided into policy optimization and Q-learning.

### Policy Optimization

As the name suggests, policy optimization directly updates the policy because of the cumulative reward. Since we are directly optimizing the policy, the algorithm is commonly on-policy, so that we only modify our policy using the policy that rolled out the last trajectory. Proximal policy optimization maximizes a surrogate objective function, which approximates the performance objective for simpler optimization. PPO has been a widely used approach because of its reliable convergence behavior and ability to be used with various types of neural networks.

### Q-Learning

A second major type of model-free RL is Q-Learning. It employs what is known as a Q-function, which essentially predicts the expected reward to-go by taking a specific action in a specific state. The action that is taken by the robot is greedily decided as the action that maximizes the Q-function. By learning the best parameters to take the best actions according to the Q-function, we indirectly optimize the policy parameters. Note that both the Q-function and policy are functions of the same parameters. Because of the indirect nature of obtaining a policy, Q-learning can be done off-policy, meaning that optimization can be done from the trajectories of any prior policy.

### Policy Optimization vs. Q-Learning
A primary difference between policy optimization and Q-learning is that policy optimization has greater stability and better trust that you have obtained an acceptable policy because the policy is being directly updated. Q-learning is generally useful when sampling efficiency is important due to the off-policy nature allowing for greater access to data. However, due to the greedy operation of choosing an action for Q-learning, Q-learning has difficulty reconciling with the fact that most robot commands are continuous.

As a result, if greater sample efficiency is desired, a common technique is to try to take advantage of the qualities of policy optimization and Q-learning. One such example is Deep Deterministic Policy Gradient, which learns both a policy and Q-function while solving the issue of taking the argmax of the Q-function in Q-learning with another neural network for the maximization.


## Model-Based RL

When an RL algorithm is model-free, the robot has a model of the environment, whether it is provided or learned. Model-free RL can further be subdivided into policy optimization and Q-learning. The two major categories can be considered algorithms that are provided the model and those that learn it.

### Provided the Model

A notable example of an architecture that is provided a model is teacher-student RL. In reality, a robot will have limited access to information. However, in training, we can have a “teacher” that has extra information about its environment. We say that the teacher has privileged information and can be a neural network, planning algorithm, or classical controller in the given environmental model. The student, which is the RL model that will be deployed, learns to imitate the teacher.

### Learning the Model

The basic idea of learning the model is that we generate synthetic environment data to increase the size of the training set. In effect, the model gains experiences without having to perform a rollout. And this synthetic data can be used in tandem with non-synthetic data or be the sole source of experiences.

### Given vs. Learned Models

While given models offer a guarantee of accurate prior physical knowledge, they come at the cost of missing dynamical properties of the environment that learned models can acquire from data. However, learned models have model bias and can cause the accumulation of errors. Lastly, learned models can be more sample-efficient given that they have synthetic data.

## Model-Free vs. Model-Based 

The benefit of having a model is that it grants the ability to predict the future and act accordingly. However, since a perfect model is essentially impossible, model bias is always introduced, which presents difficulties in sim-to-real transfer. Model-free methods are typically more sample efficient, simpler to program, and easier to modify. Model-free RL seems to be favored in terms of humanoid locomotion.

## Training Design Choices

Beyond the RL structure, robustness and generalizability in locomotion are also dependent on aspects such as whether the objectives are designed correctly, the data and experiences we collect, and how training is performed in simulation.

### Reward Shaping

One way that we can improve training is by understanding what the robot should be able to achieve by applying domain knowledge to understand what physical parameters most effectively provide a signal that the humanoid is successfully traversing. However, reward shaping can be costly and unstable. Another method to design a reward is through what is known as inverse RL, where the reward is learned from an expert demonstration.

### Sim-to-Real Transfer

Another issue that often needs to be remedied in RL is the reality gap between the simulation and the real-world. While a simulation can be close at depicting reality, it is still an approximation of both the robot and the environment. A humanoid who can walk successfully in the simulation might not be able to walk across certain surfaces or terrain; it might not even be able to walk in the real-world counterpart due to the differences and noise between simulation and the physical world.

One common method is domain randomization, where we randomize the physical characteristics of the robot or the environment, such as sensor noise, environmental alterations, and contact forces. With the humanoid train to adapt to random perturbations, the humanoid will be more reliable when it encounters the uncertainty that it will experience in the real world.

Another method is system identification, where we seek to create a fine-tuned model of a dynamic system based on how the system performs in reality. For example, this could be learning an actuator model. This can be useful because many modeling mismatches emerge from the actuator model. This is often because a motor can produce a commanded torque immediately in simulation, but a real motor has a delay and does not produce a perfect torque.

<p align="center">
  <img src="https://github.com/user-attachments/assets/e66f02dc-fd84-4cf1-ac6c-43847f27d214"
       alt="Unitree G1 humanoid in Isaac Lab on rough terrain"
       width="600" />
</p>
<p align="center">
  <em>Figure 3: Unitree G1 on uneven terrain in Isaac Lab.</em>
</p>

### Data and Access to Information
Beyond the data from the environment, there are other sources of data that humanoids can learn or use to make decisions from, including human motion and visual data.

There are a multitude of human videos on the Internet, whether specifically curated for humanoid training or uploaded by someone to share on the web. This is a massive trove of training data with one caveat: the physical structure of humans is similar but different from that of humanoid robots, which require motion retargeting, the act of mapping human motion to the humanoid body. After retargeting, the data can be adapted for RL through indirect (adversarial) methods, which learn a discriminator that tries to determine whether movements are by the trained robot or the human data. The data can also be utilized in direct tracking methods, where performance is related to the difference between the reference and policy output.

Incorporating vision into an RL model via equipment including cameras and LiDAR provides humanoids crucial information about the world. For example, a humanoid can obtain a physical map of its environment and extract data about the topography of its location to guide its motion or directly encode visual data as inputs to the RL pipeline.

# Future of Reinforcement Learning for Humanoid Locomotion

## Mobile Manipulation

Endowing a robot with the means to transport itself is only one-half of the objective towards a general-purpose robot. The second half is to imbue the skills of manipulation for the robot to meaningfully interact with the environment. Locomanipulation remains a highly open area of research, even for quadrupedal-based locomanipulation. Avenues such as hierarchical learning, which use a high-level policy to output to a low-level controller or by combining previously learned skills, have seen success for basic scenarios on a quadrupedal platform. Given that quadrupedal locomanipulation remains in the earlier stages, together with the fact that humanoid robots are harder to balance, humanoid mobile manipulation for difficult tasks over a long time horizon is a major research direction.

## Safety

Not only do humanoid robots need to be high-performing, they need to be safe, especially if they are to be deployed in the real world. A robot should be expected to not collide with itself or its surroundings at the risk of causing damage or harm to itself, others, or property. Recent strategies toward improving safety in RL impose soft constraints that punish non-beneficial but do not prohibit them, while hard constraints define the absolute boundary for the robot’s behavior. Some others take a hybrid approach, combining RL algorithms with safety filters founded upon control-theoretic techniques.

# Conclusion 

Reinforcement learning is a power tool in the repertoire of robotics engineers. The methodologies and technologies that gave bipedal robots the ability to navigate the world have grown tremendously from reactive classical controllers, real-time predictive control, advances in machine learning and computer processors, and reinforcement learning. Our discussion of the applications and formulations of RL and considerations to generate an effective RL policy is by no means comprehensive, but hopefully can provide a valuable perspective on the state of RL in the present day and what to look forward to in the future development of safe, efficient, and practical humanoid systems.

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


