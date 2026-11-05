# Visual Domain Randomization for Sim-to-Real Robotic Manipulation

## Introduction

Robotic manipulation is when a robot interacts with objects in its environment through actions such as grabbing, pushing, and lifting. These tasks require the integration of multiple systems, including visual perception, sensing, motion, and motor control. Robotic manipulation appears simple, but developing robots that can reliably perform these tasks in unfamiliar environments is a significant challenge.

One approach to training robots is through simulation. Instead of continuously training and testing a robot in a physical environment, engineers can create virtual environments where robotic systems learn to recognize objects and perform tasks. Simulation provides a controlled and scalable method for collecting training data in a way that doesn’t inconvenience or exhaust the experimenter. However, a model that performs successfully in simulation may fail when deployed on a physical robot because simulated environments can’t reproduce real-world conditions perfectly.

This is known as the **simulation-to-reality gap**, or *sim-to-real gap*. Differences in lighting, shadows, camera configurations, environments, even small things like misplaced wires can greatly affect how a robot interprets visual information.

Visual domain randomization is a method designed to reduce this gap by purposefully varying the visual characteristics of simulated environments during training. Rather than attempting to create a perfectly realistic simulation, visual domain randomization shows a machine learning model many different views of the same environment. The end goal is to develop a perception system that can recognize features even when visuals change a little.

This technique is especially useful for vision based robotic manipulation, where accurately identifying an object's position and orientation is important for successful interaction with the world.

<img width="500" height="399" alt="image" src="https://github.com/user-attachments/assets/20b7ab27-0f80-4791-83d2-2bec48fcc837" />

## Understanding the Sim-to-Real Gap

A robot trained in simulation usually receives information from virtual sensors, such as RGB cameras or depth cameras. These sensors generate observations that the robot uses to determine its next action.

For example: a robotic arm trained to pick up a cube from a table and place it in a bowl. In simulation, the cube may always appear under consistent lighting, with the same background, and from a fixed camera angle. The model will learn to identify the cube and predict its location with high accuracy due to the consistent simulated environment.

However, the physical environment may have several differences:

- Different lighting conditions can produce unexpected shadows.
- The cube's texture or color might differ from its simulated appearance.
- The physical camera might be positioned slightly off.
- Other objects might partially obstruct the cube.
- Camera images may contain noise, blur, etc.
- Differences in camera intrinsics

As a result, the model could fail to accurately identify the cube despite having performed successfully during training. This issue occurs because machine learning models can learn visual patterns that are specific to the training environment instead of than features that generalize to new environments. For example, a model may associate a specific background color with the object's location instead of learning to recognize the object's geometry. Reducing dependence on these irrelevant features is one of the main motivations behind visual domain randomization.

<img width="578" height="415" alt="image" src="https://github.com/user-attachments/assets/a5b9015c-d99b-4796-ba93-cb9017059a6f" />[text](url)

## How Visual Domain Randomization Works

Visual domain randomization introduces variability into simulated training in a controlled manner. During training, certain parameters are modified at random so that the same robotic task is presented under many different visual conditions. This is similar to the physical data collection method of varying parameters so the model learns properly. 

Common parameters include:

| Parameter | Example of Randomization | Purpose |
|---|---|---|
| Object color | Changing a cube from red to blue or yellow| Reduces dependence on specific colors |
| Surface texture | Applying different patterns to objects and tables | Improves recognition amongst materials |
| Lighting | Changing light color, opacity, or direction | Improves robustness to shadows and brightness |
| Camera position | Modifying camera angle and distance | Improves resistance to camera placement differences |
| Background | Changing the surrounding environment variables | Reduces dependence on background features |

After a set amount of training iterations, the simulation generates a new combination of these parameters, changing only one parameter to create controlled variability. However, the underlying task needs to stay consistent even with the appearance changes. For instance, regardless of whether a cube is blue, yellow, etc, the robot must still determine its location and pick it up successfully.

This encourages the model to learn features that remain useful across different environments instead of memorizing specific scene elements.

### Mathematical Representation

Visual domain randomization can be represented using a rendering function:

\[
I = R(s,\theta)
\]

Where:

- \(I\) represents the rendered image.
- \(R\) is the simulation's rendering function.
- \(s\) is the scene state, including object positions and geometry.
- \(\theta\) represents visual parameters like lighting, textures, camera properties, etc.

For each set of training episodes, a new set of visual parameters is sampled from a probability distribution:

\[
\theta \sim p(\theta)
\]

The rendered image changes according to the sampled parameters, but the information needed to complete the manipulation task is still available. Then, a perception model or robotic control policy can be trained across these randomized observations. Ideally, the resulting model should perform effectively on real world images even when their appearances differ from individual simulated examples.

### Camera Intrinsic Randomization
In addition to differences in lighting and textures, variations in camera intrinsic parameters can contribute to the sim-to-real gap. Camera intrinsics, including focal length and lens distortion, determine how 3D objects are projected onto a 2D image. A camera used in simulation may have different intrinsic parameters from the physical camera deployed on a robot, causing objects to appear at different scales or locations even if their physical positions remain unchanged. For vision based robotic manipulation, these differences can affect object detection and pose estimation, making it harder to complete simple pick and place tasks. 

A robotic arm trained using a simulated camera with a shorter focal length may see objects that appear larger when seen through a real camera with a longer focal length. To address this discrepancy, camera calibration can be used to obtain the intrinsic matrix of the physical camera. These parameters can then be applied to the simulated camera to recreate similar projection characteristics.

<img width="982" height="490" alt="image" src="https://github.com/user-attachments/assets/6d6e2997-d589-475e-99ae-2871f04c4a17" />

## Application to Robotic Manipulation

Visual domain randomization is extremely relevant to robotic systems that use cameras to guide physical interactions with objects and train models using single or multi camera data. Consider a robotic arm performing a pick-and-place task: the robot must locate the block, determine an appropriate grabbing position, move its gripper toward the object, close it and place the object at a target location.

A vision based manipulation pipeline consists of the following stages:

**Visual Observation → Object Detection → Object Localization → Grab Planning → Robot Control → Physical Manipulation**


## References

1. Tobin, J., et al. (2017). *Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World.* IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS). https://arxiv.org/abs/1703.06907

2. Garcia, R., et al. (2023). *Robust Visual Sim-to-Real Transfer for Robotic Manipulation.* IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS). https://arxiv.org/abs/2307.15320

3. Andrychowicz, M., et al. (2020). *Learning Dexterous In-Hand Manipulation.* The International Journal of Robotics Research. https://arxiv.org/abs/1808.00177

4. Tobin, J., et al. (2017). *Domain Randomization and Generative Models for Robotic Grasping.* https://arxiv.org/abs/1710.06425
