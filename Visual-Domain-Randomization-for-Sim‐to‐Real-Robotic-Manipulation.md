
# Visual Domain Randomization for Sim-to-Real Robotic Manipulation

## Introduction

Robotic manipulation involves robots interacting with objects through actions such as grasping, lifting, and placing. These tasks require visual perception, sensing, motion planning, and motor control. Although simulation provides an efficient way to train robotic systems, models that perform successfully in virtual environments may fail when deployed on physical hardware.

This discrepancy is known as the **simulation-to-reality gap**, or *sim-to-real gap*. Differences in lighting, textures, backgrounds, camera configurations, and sensor noise can affect how robots interpret visual information.

**Visual domain randomization (DR)** reduces this gap by deliberately varying the appearance of simulated environments during training [1]. Rather than creating a perfectly realistic simulation, DR exposes models to many different visual conditions, encouraging them to learn features that generalize to the physical world.

**Learning Objectives:** This article explains how visual domain randomization works, how camera intrinsics can be calibrated and randomized, and how these techniques support robotic manipulation. Readers will also learn how to select randomization parameters, design a simple experiment, and evaluate its effectiveness.

## Understanding the Sim-to-Real Gap

Robots trained in simulation typically receive observations from virtual sensors, such as RGB or depth cameras.

Consider a robotic arm trained to pick up a cube and place it inside a bowl. In simulation, the cube might always appear under identical lighting, against the same background, and from a fixed camera viewpoint. The model may learn to identify it accurately under these conditions.

However, real environments introduce differences:

- Lighting can produce unexpected shadows and reflections.
- Object colors and textures may vary.
- Camera positions and orientations may differ.
- Objects may be partially obstructed.
- Camera images may contain noise or blur.
- Camera intrinsic parameters may differ.

**Camera intrinsics** describe how three-dimensional points are projected onto a two-dimensional image, including focal length and principal point.

Another problem is **shortcut learning**, where a model relies on incidental visual patterns rather than task-relevant features. For example, a model may associate a particular background color with the cube's location instead of recognizing its geometry.

Visual domain randomization helps reduce this dependence by exposing the model to diverse appearances of the same task.

<img width="1009" height="384" alt="image" src="https://github.com/user-attachments/assets/4a95c427-091d-4625-9a81-8975ee0be0d2" />


*Figure 1. Comparison of simulated robotic manipulation, domain-randomized observations, and physical robot execution across two manipulation tasks. Source: Garcia et al. [2].*

As Figure 1 demonstrates, simulated scenes can differ significantly from their real-world counterparts. Domain randomization introduces visual variation during training to help the robotic system tolerate these differences.

## How Visual Domain Randomization Works

Visual domain randomization modifies selected rendering parameters during training. The objective is to encourage models to recognize task-relevant features despite changes in appearance.

**Table 1. Common visual domain randomization parameters.**

| Parameter | Randomization Example | Purpose |
|---|---|---|
| Object color | Red, blue, or yellow cube | Reduces color dependence |
| Surface texture | Different tabletop patterns | Improves material generalization |
| Lighting | Changing intensity and direction | Improves shadow robustness |
| Camera position | Changing angle and distance | Improves viewpoint robustness |
| Camera intrinsics | Varying focal length | Handles projection differences |
| Background | Changing surrounding textures | Reduces shortcut learning |
| Sensor effects | Adding noise or blur | Approximates real camera artifacts |

Multiple parameters are typically randomized **jointly**, rather than changing only one parameter at a time.

For example, one training episode may contain a blue cube on a patterned table under dim lighting. Another may contain a yellow cube under bright lighting with a different camera viewpoint.

An **episode** represents one complete attempt at a robotic task, from its initial state until success, failure, or termination.

Although the appearance changes, the objective remains consistent: locate the cube, grasp it, and place it inside the bowl.

<img width="2027" height="1093" alt="fig2_randomization_opaque" src="https://github.com/user-attachments/assets/5ce63e8c-2ef8-4ea4-b2fb-32d56f6df3a3" />

*Figure 2. Comparison of visual domain randomization in simulation and data augmentation on real-world robotic observations. The simulated scenes show variations in object appearance, background textures, and lighting. Source: RL-Co research project [4].*

Figure 2 illustrates two related approaches. Visual domain randomization modifies the simulated environment before rendering, while real-data augmentation transforms observations collected from physical hardware. Both introduce visual diversity, but they operate on different data sources.

### Mathematical Representation

A randomized simulated image can be represented using:

$$
I=R(s,\theta)
$$

where:

- $I$ is the rendered image.
- $R$ is the rendering function.
- $s$ represents object positions and geometry.
- $\theta$ represents visual parameters.

During training, parameters are sampled from a probability distribution:

$$
\theta\sim p(\theta)
$$

For example, lighting intensity may be sampled uniformly:

$$
L\sim U(0.5,1.5)
$$

Here, $L$ multiplies the baseline lighting intensity. A value of 0.5 produces half the intensity, while 1.5 produces 1.5 times the intensity.

The choice of $p(\theta)$ matters. Narrow ranges may not cover real-world conditions, while excessively broad ranges can produce unrealistic scenes that make learning more difficult.

Ideally, randomization ranges should reflect expected deployment conditions and be refined through validation experiments.

## Worked Example: Cube-to-Bowl Manipulation

Consider a simulated robotic arm tasked with identifying a cube, grasping it, and placing it inside a bowl.

The environment contains a robotic arm, cube, bowl, table, and RGB camera. The task remains unchanged while visual characteristics are randomized.

**Table 2. Illustrative randomization ranges.**

| Parameter | Example Range |
|---|---|
| Lighting intensity | 0.5–1.5× baseline |
| Cube color | Random RGB colors |
| Table texture | Plain, wood, patterned |
| Camera translation | ±2 cm |
| Camera rotation | ±5° |
| Focal length | 90–110% of calibrated value |

*These are illustrative settings, not experimentally measured values.*

During one episode, the cube may appear red on a white table. During another, it may appear blue under dim lighting with a rotated camera.

Because multiple characteristics change together, the model cannot depend on a single color, background, or viewpoint.

### Example Training Procedure

A simplified experiment can follow these steps:

1. Create a simulated robot, cube, bowl, table, and camera.
2. Configure the camera using approximate real-camera parameters.
3. Generate a baseline dataset without randomization.
4. Generate a second dataset with randomized visual parameters.
5. Train equivalent perception models on both datasets.
6. Evaluate both models on unseen simulated and real images.
7. Compare object localization accuracy.

Localization error can be measured using:

$$
e=\sqrt{(x_p-x_g)^2+(y_p-y_g)^2}
$$

where $(x_p,y_p)$ is the predicted cube position and $(x_g,y_g)$ is its ground-truth position, expressed in the same coordinate frame.

Lower localization error indicates more accurate position estimation.

An **ablation study** can also be performed by disabling individual randomization parameters. For example, comparing lighting-only, camera-only, and combined randomization helps determine which parameters improve performance most.

## Camera Intrinsic Mapping and Randomization

Camera intrinsics determine how three-dimensional objects are projected onto a two-dimensional image.

For an ideal pinhole camera, the intrinsic matrix is:

$$
K=
\begin{bmatrix}
f_x & 0 & c_x \\
0 & f_y & c_y \\
0 & 0 & 1
\end{bmatrix}
$$

where:

- $f_x$ and $f_y$ are focal lengths in pixels.
- $c_x$ and $c_y$ are the principal-point coordinates.

The projection of a camera-frame point $(X,Y,Z)$ onto image coordinates $(u,v)$ is:

$$
u=f_x\frac{X}{Z}+c_x
$$

$$
v=f_y\frac{Y}{Z}+c_y
$$

These equations explain why different camera intrinsics affect object localization.

For example, a camera with a longer focal length produces a larger projected image of an object than a shorter-focal-length camera, assuming identical geometry, camera pose, and image resolution.

### Camera Calibration and Intrinsic Mapping

**Camera calibration** estimates camera parameters, often using images of a known calibration pattern.

Calibrated real-camera intrinsics can be applied to the simulated camera to reproduce similar projection characteristics.

For ideal undistorted cameras with aligned viewpoints, corresponding image coordinates can be mapped using:

$$
p_{real}\sim K_{real}K_{sim}^{-1}p_{sim}
$$

where $K_{sim}$ and $K_{real}$ are the simulated and physical intrinsic matrices.

This transformation accounts for focal length and principal-point differences under the stated assumptions. Different camera viewpoints require additional geometric transformations and scene depth. Lens distortion requires separate correction.

<img width="810" height="535" alt="image" src="https://github.com/user-attachments/assets/b05cfcc0-617e-4f5b-82a3-9e5c2e3335b8" />

*Figure 3. Camera calibration patterns illustrating fisheye lens distortion and image correction. Camera calibration is necessary to estimate optical parameters and account for geometric distortion. Reference: OpenCV fisheye camera model [5].*

Figure 3 demonstrates that camera images may contain geometric distortion. In robotic manipulation, these distortions can affect the apparent position of an object, making accurate calibration important for spatial localization.

### Randomizing Camera Intrinsics

Calibration reduces systematic differences, but it does not teach the model to tolerate camera variations.

Intrinsic randomization introduces controlled changes around calibrated parameters.

For example:

$$
f_x'=f_x(1+\delta_f)
$$

where:

$$
\delta_f\sim U(-0.1,0.1)
$$

This varies the focal length within ±10% of its calibrated value.

Similarly:

$$
c_x'=c_x+\delta_c
$$

where $\delta_c$ is a randomly sampled pixel offset.

Changing focal length affects the cube's apparent size, while changing the principal point shifts its projected position.

**Intrinsic mapping reduces known projection differences, while intrinsic randomization improves robustness to uncertainty.**

## Application to Robotic Manipulation

A typical vision-based robotic manipulation pipeline follows:

**Visual Observation → Object Detection → Object Localization → Grasp Planning → Robot Control → Physical Manipulation**

After locating the cube in an image, the robot must estimate its three-dimensional position.

If depth information is available, image coordinates can be converted into camera-frame coordinates:

$$
X=\frac{(u-c_x)Z}{f_x}
$$

$$
Y=\frac{(v-c_y)Z}{f_y}
$$

where $Z$ is measured depth along the camera's optical axis.

These coordinates can then be transformed into the robot's coordinate system:

$$
P_{robot}=T_{robot\leftarrow camera}P_{camera}
$$

where $T_{robot\leftarrow camera}$ represents the calibrated camera-to-robot transformation using homogeneous coordinates.

For the cube-to-bowl task, this transformation supports determining the cube's physical location for grasp planning.

Although domain randomization improves perception robustness, accurate calibration, motion planning, and motor control remain necessary for successful manipulation.

## Research Results and Practical Impact

Tobin et al. [1] demonstrated that object localization models trained with randomized synthetic images could transfer to real environments without requiring photorealistic rendering.

Their approach achieved approximately **1.5 cm average real-world localization error** in the evaluated setup.

Garcia et al. [2] investigated visual randomization strategies involving textures, lighting, object colors, and camera parameters.

Their research used an **offline cube-localization proxy task** to evaluate randomization configurations before training complete manipulation policies.

A proxy task is a simplified evaluation problem used to estimate the effectiveness of a more complex system.

Their optimized approach achieved an **average 93% success rate across the tested real-world manipulation tasks** [2].

These results demonstrate that selecting appropriate randomization settings can significantly influence sim-to-real performance. However, the reported values are specific to the researchers' experimental setups.

## Comparing Sim-to-Real Approaches

Visual domain randomization is one of several techniques used to reduce the sim-to-real gap.

**Table 3. Comparison of sim-to-real approaches.**

| Technique | Main Approach | Limitation |
|---|---|---|
| High-fidelity simulation | Reproduce realistic environments | Expensive modeling |
| Visual domain randomization | Train across different appearances | Depends on selected ranges |
| Camera calibration | Match camera geometry | Does not address all visual differences |
| Real-world fine-tuning | Adapt models using real observations | Requires physical data |
| Dynamics randomization | Vary friction, mass, and forces | Does not directly address visual differences |

These approaches can be combined. For example, calibration can align camera geometry, visual randomization can improve perception robustness, and dynamics randomization can address physical differences.

Leibovich et al. [6] investigated how different domain randomization configurations can be evaluated to support model selection for real-world deployment.

<img width="1102" height="285" alt="image" src="https://github.com/user-attachments/assets/21a7f603-b4a1-4d76-a9fc-31821aa94c00" />

*Figure 4. Simulated observations under heavy, mild, and disabled domain randomization, compared with a real-world robotic observation. Source: Leibovich et al. [6].*

Figure 4 illustrates how changing randomization strength affects the appearance of training observations. Heavy randomization introduces substantial visual variation, while mild randomization produces scenes closer to the original simulation.

However, stronger randomization is not automatically better. The optimal configuration depends on how well the training distribution represents conditions encountered during real-world deployment.

## Limitations and Challenges

Despite its advantages, visual domain randomization does not eliminate every sim-to-real discrepancy.

First, selecting appropriate randomization ranges is challenging. Narrow ranges may fail to represent physical conditions, while excessive variation can introduce unrealistic images.

Second, visual randomization primarily addresses appearance differences. Physical factors such as friction, object mass, contact forces, and actuator behavior can still cause manipulation failures.

Finally, successful simulated performance does not guarantee real-world success. Physical testing is necessary to confirm that improved visual perception translates into reliable manipulation.

## Conclusion

Visual domain randomization improves sim-to-real transfer by training robotic perception models across diverse visual conditions. Randomizing lighting, textures, backgrounds, and camera properties encourages models to learn task-relevant features instead of incidental patterns.

The cube-to-bowl example illustrates how these techniques can improve object localization and support robotic manipulation.

Camera calibration and intrinsic mapping reduce systematic differences between simulated and physical cameras, while intrinsic randomization improves robustness to remaining uncertainty.

Research demonstrates the benefits of carefully selected randomization strategies. However, reliable robotic manipulation still requires accurate calibration, physical control, and real-world validation.

## References

[1] J. Tobin et al., "Domain Randomization for Transferring Deep Neural Networks from Simulation to the Real World," in *Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2017, pp. 23–30. [Paper](https://arxiv.org/abs/1703.06907).

[2] R. Garcia et al., "Robust Visual Sim-to-Real Transfer for Robotic Manipulation," in *Proc. IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS)*, 2023, pp. 992–999. [Paper](https://arxiv.org/abs/2307.15320).

[3] M. Andrychowicz et al., "Learning Dexterous In-Hand Manipulation," *The International Journal of Robotics Research*, 2020. [Paper](https://arxiv.org/abs/1808.00177).

[4] RL-Co, "Sim-Real Co-Training for VLA Models." [Project Page](https://rl-co-training.github.io/).

[5] OpenCV, "Fisheye Camera Model." [Documentation](https://docs.opencv.org/3.0.0/db/d58/group__calib3d__fisheye.html).

[6] G. Leibovich et al., "Validate on Sim, Detect on Real—Model Selection for Domain Randomization," in *Proc. IEEE International Conference on Robotics and Automation (ICRA)*, 2022. [Paper](https://arxiv.org/abs/2111.00765).
