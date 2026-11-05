Introduction

We live in an artificial world. The world around us is largely built by humans, for humans. Consequently, if we desire to engineer machines capable of navigating and function in environments designed for pwople it follows that the anatomy of such machines be humanoid in shape. However, that’s easier said than done. 

Moravec’s paradox says that tasks that are easy for humans are often difficult for computers, and vice versa. For example, computers can outperform humans in chess and quickly compute billions of calculations, but cannot yet easily walk reliably in a physical body. There have been notable strides in terms of humanoid locomotion, including when a Honor’s humanoid robot, Lightning broke the half-marathon human record at the Beijing E-Town Half Marathon and when Tiangong Ultra broke Usain Bolt’s 100 meter-record at the World Humanoid Robot Games. However, these achievements occurred in relatively structured settings. In the half-marathon, the robots had privileged information through a mapped course, while the 100 meter run only demonstrated running on flat, straight, and unobstructed ground. Achieving full autonomy in diverse and dynamic environments remain a significant challenge in the field of humanoid robotics.

Reinforcement learning has emerged as a powerful tool to developing robust and adaptable locomotion policies. In this article, we will analyze the developments that motivated the adoption of reinforcement learning (RL) in humanoid locomotion, the general architecture, and design choices in modern RL systems.

Before Reinforcement Learning (Classical Control)

Before reinforcement learning, or even learning-based methods, there were the classical control methods. The basis of classical control relied on having a physical analytical model of the dynamics of the system. 

These models could be either full-order, meaning that the model encompasses the both the internal and external dynamics of the robot, or reduced-order, where and only the certain descriptive parameters are preserved. Due to the limitations of computation, early control methods were typically reactive with little to no planning. There are two main types of classical real-time feedback control, linear-feedback control and nonlinear-feedback control, which ultilize reduced- and full-order models, respectively.

As computational power developed, control systems were able to gain predictive capabilities. The key idea of predictive control is essentially minimizing a cost function that evaluates how close a system is to achieve a set objective given the dynamics and physical constraints over a future time-window.

Despite advances in classical control methods, there are several major problems that they encounter. One is that it hinges on accurate state estimation, which introduces another degree of error. There is also the reliance of an accurate model. Reduced-order models reduce computation time, but there is information loss. On the other hand, full-order models describe the system model accurately, but are more computationally intensive and still miss features such as friction and noise. Even with advances in computation, many full-order models and even online reduced-order predictive model cannot function in real-time scenarios and can only be tested simulation.

With that being said, classical controls continues to provide a fundamental foundation for locomotion. The application of controllers such as proportional-derivative control to provide the low-level bridge to higher-level data-driven methods, the idea of optimizing a cost function, the intepretability of classical control, and hybrid methods, are just some of the many cases of which classical control is still prevalent in the state-of-the-art. This is mostly outside of the scope of this article, but it illustrates how the history of controls leads into a learning-based paradigm.

Reinforcement Learning

Hardware-enabled simulation

With the invention of the graphics processing unit (GPU), computers gained the ability to execute parallelized calculations and simulations. This astronomical increase in speed and efficiency brought by GPUs allowed for the modern compute-intensive machine learning algorithms to flourish. Combined with the advances in physics simulator quality, reinforcement learning became a viable and successful approach to teaching humanoids to walk. A researcher or engineer could customize the environment and produce simulations in parallel, obtaining years worth of learning in a just a couple of hours.

Background

In layman’s terms, a reinforcement learning algorithm allows the humanoid robot to learn through trial-and-error by interacting with the environment. Depending on the actions the robot takes, the robot receives a certain reward, and it’s goal is to maxmize this award.


We can state the problem as a partially observable Markov decision process (POMDP). A Markov decision process is a model that tells us that the reward and the next state depends only on the taking a certain action in the immediate previous state. A POMDP simply tells us that we do not perfectly know the state since we can only infer that state from a partial observation about the environment.

Formally, the aim is to maximize the following:

[insert eq]

Deep reinforcement learning (DRL) specifically uses neural networks as function approximators and will be the focus of our discussion from here on out. When we refer to RL, assume that we mean DRL.

There are two main types of RL algorithms, model-free and model-based RL. The next sections will talk about what they are and their pros and cons.

Model-Free RL

When an RL algorithm is model-free, the robot does not have a model of the environment whether it is provided or learned. The model should contain both a state transition and reward function. Model-free RL can further be subdivided into policy optimization and Q-learning.

Policy optimization

As the name suggests, policy optimization directly updates the policy [insert pi] because on the cumulative reward. Since we are directly optimizing the policy, the algorithm is commonly on-policy, so that we only modify our policy using the policy that rolled out the last trajectory. Proximal policy optimization, which maxmizes a surrogate objective function, which approximates the performance objective for simpler optimization. PPO has been a widely used approach because of its reliable convergence behavior and ability to be used with various types neural networks.

Q-Learning

A second major type of model-free RL is Q-Learning. It employs what is known as a Q-function which essentially predicts the expected reward to-go by taking a specific action in a specific state. The action that is taken by the robot is greedily decided as the action that maximizes the Q-function. By learning the best parameters to take the best actions according to Q-function, we indirectly optimize the policy paramaters. Note that both the Q-function and policy are functions of the same parameters. Because of the indirect nature of obtaining a policy, Q-learning can be done off-policy, meaning that optimization can be done from the trajectories of any prior policy.

Policy Optimization vs. Q-Learning
The primary differences between policy optimization and Q-learning is that policy optimization has greater stability and and better trust that you have obtained an acceptable policy because the policy is being directly updated. Q-learning is generally useful when sampling effciency is important due to the off-policy nature allowing for greater access to data. However, due to the greedy operation of choosing an action for Q-learning, Q-learning has difficulty reconciling with the fact that most robot commands are continuous.

As a result, if greater sample efficiency is desired, a common technique is to try to take advantage of the qualities of policy optimization and Q-learning. One such example is Deep Deterministic Policy Gradient, which learns a both a policy and Q-function, while solving the issue of taking the argmax of the Q-function in Q-learning with another neural network the maximzation.


Model-Based RL

When an RL algorithm is model-free, the robot has a model of the environment whether it is provided or learned. Model-free RL can further be subdivided into policy optimization and Q-learning. The two major categories can be considered algorithms that are provided the model and those that learn it.

Provided the Model

A notable example of a architecture that is provided a model is teacher-student RL. In reality, a robot will have limited access to information. However, in training, we can have a “teacher” that has extra information about its environment. We say that the teacher has privileged information and can be a neural network, planning algorithm, or classical controller in the given envrionmental model. The student, which is the RL model that will be deploy learns to imitate the teacher.

Learning the Model

The basic idea of learning the model is that we generate synthetic environment data to increase the size of the training set. In effect, the model gains experiences without having to perform a rollout. And this synthetic data can be used in tandem with non-synthetic data or be the sole source of experiences.

Given vs. Learned Models

While provided models offer a a guarantee of accurate prior physical knowledge, but at the cost of missing dyanmical properties of the environment which learn models can acquire from data. However, learned mores have model bias and can cause accumulation of errors. Lastly, learned models can be more sample-efficient given that they have synthetic data.

Model-Free vs Model-Based 

The benefit of having a model is that it grants the ability predict the future and act accordingly. However, since a perfect model is essentially impossible, model bias is always introduced, which presents difficulties in sim-to-real-transfer. Model-free methods are typically more sample efficient, simpler to program, and modify. Model-free RL seems to be favors in terms of humanoid locomotion.

Training Design Choices

Beyond the RL structure, robustness and generalizability in locomotion is also depedent aspects such as whether the objectives are designed correct, the data and experiences we collect, and how training is performed in simulation.

Reward shaping

One way that we can improve training is by understand what the robot should be able to achieve by applying domain knowledge to understand what physical parameters most effectively provide a signal that the humanoid is successfully traversing. However, reward shaping can be costly and unstable. Another method to design reward is through what is known as inverse Rl, where the reward is learned from an expert demonstration. The table below list common physical quantities used for creating reward functions:

[insert]

Sim-to-real transfer

Another issue that often needs to be remedied in RL is the reality gap between the simulation and the real-world. While a simulation can be close at depicting reality, it is still an approximation of both the robot and the environent. A humanoid who can walk successfully in the simulation might not be able to walk across certain surfaces or terrain; it might not even be able to walk in the real-world counterpart due to the differences and noise between simulation and the physical world.

One common method is domain randomization, where we randomize the physical characteristics of robot or the environment such as sensor noise, environmental alterations, and extra forces. With the humanoid train to adapt to random pertubations, the humanoid will be more reliable when it encounters the uncertainty that it will experience in the real world.

Another method is system identification