# Introduction
Camera depth perception (a vital part of range imaging and 3D computer vision) is how software estimates the distance of objects relative to the face of the camera. Usually cameras capture scenes as two-dimensional arrays of color. In other words, cameras compress a 3D world onto a flat plane and disregard geometric depth. Computer vision systems recover depth using principles from projective geometry, optics, and signal processing. The goal is to produce a depth map, an array where each pixel value represents distance. This depth map can be used to transform 2D color arrays into 3D representations for spatial reasoning.

# Passive Depth Sensing
Depth sensing can be done passively, which means that the camera relies only on ambient light without projecting any light itself on the scene. Because passive systems do not emit any light they consume a negligible amount of power. They also avoid mutual interference, an issue that comes up when multiple sensors operate in the same space.

## Stereo Vision
One method of passive sensing is stereo vision. Stereo vision tries to mimic human binocular vision. Specifically, stereo vision aims to capture a scene with two synchronized cameras separated by a fixed distance, $b$. By measuring the horizontal shift of the scene between the left and right cameras the system reconstructs 3D geometry. 

The three stage pipeline is as follows:

1. Epipolar Rectification: Images captured by the camera sensor are aligned horizontally so corresponding pixels across both sensors lie on the same horizontal line ($y_L = y_R$).
2. Disparity Estimation: The system matches identical features in the left and right image. The shift in horizontal pixels between the two views is the disparity ($d = x_L - x_R$).
3. Triangulation: Finally, using similar triangles made up of the optical centers, image planes, and target point, depth ($Z$) is computed from the camera's focal length ($f$), baseline ($b$), and measured disparity ($d$, in pixels) as in Figure 1.

$$Z = \frac{f \cdot b}{d}$$

From the formula it can be noticed that disparity ($d$) is inversely proportional to depth. Nearby objects exhibit large horizontal shifts. 

One key limitation of stereo vision is that it struggles in textureless or uniform environments (like blank walls) because it is difficult to find distinct features to match between images.

![image](https://github.com/user-attachments/assets/0e9506e3-37d0-466e-ba4d-aa0fcc38e46c) <br>
*Fig. 1: Epipolar geometry and stereo triangulation setup showing optical centers, baseline $b$, focal length $f$, disparity $d$, and target depth $Z$.*

**Worked Example:** Consider a calibrated stereo camera rig with a baseline $b = 0.12\text{ m}$ (120 mm) and a focal length $f = 700\text{ pixels}$. If a pedestrian's jacket produces a horizontal shift of $d = 35\text{ pixels}$ between the left and right rectified images, their distance from the camera is:

$$Z = \frac{700\text{ px} \times 0.12\text{ m}}{35\text{ px}} = 2.4\text{ m}$$

If the pedestrian walks away to $Z = 12\text{ m}$, the disparity shrinks to $d = 7\text{ pixels}$. Because disparity is inversely proportional to depth ($d \propto 1/Z$), differentiating with respect to $d$ reveals that depth quantization error grows quadratically with distance ($\Delta Z \approx \frac{Z^2}{f \cdot b} \Delta d$). Consequently, passive stereo provides high precision at close range but degrades rapidly at long distances unless the baseline $b$ is widened.

## Monocular Depth Estimation
Unlike stereo vision systems monocular systems use only one RGB camera. Given the absence of a second camera the resulting 2D projection can be reached from an infinite number of object sizes and depths. There is no clean mathematical way to figure out the depth. Modern single camera systems use convolutional neural networks (CNNs) and vision transformers (ViTs) which are trained on large 3D datasets to infer depth through context (such as KITTI and NYU Depth V2) [3]. 

Instead of solving projective geometry these neural networks infer depth by combining semantic priors with monocular cues:
- Known Object Scale Priors: During training a network learns the physical dimensions ($H_{\text{real}}$) of common classes like a sedan ($\approx 1.5\text{ m}$ tall) or an adult pedestrian ($\approx 1.7\text{ m}$ tall). When the network detects a car taking up a bounding box of height $h$ pixels in a test frame, its features implicitly approximate the pinhole camera relation ($Z \approx f \cdot \frac{H_{\text{real}}}{h_{\text{pixels}}}$). This anchors relative depth estimates to the real world's metric scale.

- Global Contextual Cues: Transformer attention layers take in scene-wide geometric cues including linear perspectives (like parallel road markings), occlusion boundaries (figuring out which surface edge overlaps another), and texture gradients (surface patterns become denser as distance increases) [3].

# Active Depth Sensing

Unlike passive sensing active methods use their own light on their environment to calculate depth of the surfaces around them. They commonly use infrared (IR) light and measure the reflected signal [2].

## Structured Light
Structured light systems project a known pattern of infrared light (which is invisible to the human eye) across a scene. Typically this light is sent at 850 nm or 940 nm. When the pattern (which could be grids, stripes, or random speckles) lands on ambient surfaces, they are distorted. An offset infrared sensor records these distorted patterns and calculates surface depth by comparing its deformed coordinates against a ground truth reference map of a flat surface. This technology is what powers many consumer depth cameras like Xbox Kinect or Apple's Face ID.

## Time-of-Flight 
Another approach is using time-of-flight sensors. This approach determines distance by measuring the round-trip travel time of emitted light [2]. Light is pulsed onto the scene and a special CMOS sensor array records the reflected photons according to the formula: 

$$d = \frac{c \cdot t}{2}$$

In this formula $c$ is the speed of light, $t$ is the elapsed round trip time, and $d$ is the surface depth.

There are two main ways to implement a time-of-flight approach [2]. 
- One is Direct ToF where the total round-trip time of light pulses is measured. For example, an ultra-short nanosecond laser pulse is emitted and uses Single-Photon Avalanche Diodes (SPADs) coupled with high-precision Time-to-Digital Converters (TDCs) to directly timestamp photon arrivals. dToF is great at measuring at long ranges (up to hundreds of meters) and does well to resist the effects of ambient sunlight. 
- Another is indirect time-of-flight where a continuous amplitude-modulated light wave is emitted. Depth is then calculated by evaluating the phase shift between the waveform that was transmitted versus the waveform reflected. For example, a continuous, amplitude-modulated infrared sine wave at modulation frequency $f = 50\text{ MHz}$ (typically the frequency is in the 20-100 MHz range). Instead of timing individual photons like with dToF each pixel integrates incoming charge across multiple shutter windows to measure the phase delay ($\Delta \phi$, in radians) between the transmitted and reflected waves. The depth is then given by $d = \frac{c \cdot \Delta \phi}{4 \pi f}$ [2].

Table I summarizes the operating ranges, ambient light sensitivity, and primary trade-offs across passive and active camera depth sensing modalities.

| Sensing Modality | Mechanism | Typical Range | Ambient Light Sensitivity | Primary Limitation |
| :--- | :--- | :--- | :--- | :--- |
| **Passive Stereo** | Two RGB cameras + triangulation | $0.5\text{ m} \text{–} 30\text{ m}$ | Low (requires ambient light) | Struggles on textureless walls; $\Delta Z \propto Z^2$ |
| **Monocular DL** | Single RGB + CNN/ViT inference | $0.5\text{ m} \text{–} 100\text{ m}$ | Low (requires ambient light) | Scale drift on unseen object classes |
| **Structured Light** | Coded IR dot/stripe pattern distortion | $0.2\text{ m} \text{–} 5\text{ m}$ | High (washed out by sunlight) | Short range; outdoor interference |
| **Direct ToF (dToF)** | Pulsed laser + SPAD photon timing | $0.5\text{ m} \text{–} 250\text{ m}$ | Low (narrow-band IR filters) | Higher hardware cost; lower spatial resolution |
| **Indirect ToF (iToF)** | Continuous modulated IR phase shift | $0.2\text{ m} \text{–} 10\text{ m}$ | Moderate | Multi-path interference in corners |

*Table I: Comparison of primary camera depth sensing modalities across operating range, environmental robustness, and architectural trade-offs.*


# Post-Processing and 3D Scene Reasoning
Getting the raw depth measurements is only the first stage in actually getting computers to "see" depth. Raw depth frames often have sensor noise. For example, "flying pixels" along sharp object boundaries, multi-path reflections, and missing values (NaN or 0) on dark surfaces. Before using the data to reason about the environment the data collected needs to be filtered and converted into structured 3D representations as illustrated in Figure 2.

![image](https://github.com/user-attachments/assets/72a4b097-a5be-43df-98c2-1a3ee7a13abc)<br>
*Fig. 2: 3D perception pipeline converting an RGB image into a 2D depth map tensor and a back-projected 3D point cloud.*

## Data Representations: How Computers Store 3D Data
- **Depth Maps ($H \times W$ Tensors)**: At the lowest level, depth is stored as a 2D single-channel matrix (or PyTorch tensor) of shape $(H, W)$. Each pixel $(u, v)$ holds a 32-bit floating-point distance $Z$ in meters or a 16-bit unsigned integer in millimeters. Combining this channel with color produces a 4-channel RGB-D tensor of shape $(H, W, 4)$.
- **Point Clouds ($N \times 3$ Arrays)**: 2D depth grids distort true 3D Euclidean distances due to perspective foreshortening. As a result, algorithms back-project each valid pixel $(u, v, Z)$ into 3D camera coordinates $(X, Y, Z)$ using the camera's intrinsic parameters. The intrinsic parameters are focal lengths $(f_x, f_y)$ and optical principal point $(c_x, c_y)$:

$$X = \frac{(u - c_x) \cdot Z}{f_x}, \quad Y = \frac{(v - c_y) \cdot Z}{f_y}$$

The transformation results in an unordered set of $N$ points stored as an $N \times 3$ coordinate array [4]. 
- **Voxel Grids and Triangle Meshes**: To enable fast collision checking and convolutional processing, point clouds are often "quantized" into regular 3D grids (voxels, basically a 3D version of a pixel) or connected into triangle meshes that model continuous object surfaces.

## Filtering and Downstream Spatial Reasoning
- **Edge-preserving filtering and depth completion**: Algorithms apply filters to smooth depth noise across flat surfaces without blurring sharp discontinuities at object edges. Missing holes caused by shiny surfaces are usually filled with neural depth-completion networks.
- **3D segmentation and grasp planning**: Deep architectures like PointNet process point clouds and voxel grids directly to segment individual objects from supporting planes (like isolating a coffee mug from a table) [4].
- **Simultaneous localization and mapping (SLAM)**: Mobile robots can track their own trajectory in real time by aligning consecutive point clouds frame by frame using **Iterative Closest Point (ICP)** registration while fusing measurements into a cohesive 3D map [5].


# Applications
- **Autonomous Vehicles**: Self-driving cars combine multi-baseline stereo cameras, dToF LiDAR, and radar into a unified 3D voxel occupancy grid. Sensor fusion ensures redundancy. LiDAR supplies high-precision 3D point clouds at night while stereo RGB cameras capture high-resolution semantic details like traffic lights and lane markings that laser beams cannot figure out.
- **Robotic Manipulation and Surgery**: Warehouse robots and robotic surgical platforms like the Intuitive da Vinci system use short-range structured light or miniature stereo endoscopes to reconstruct dense local point clouds of workspaces and anatomical tissue. Computing surface normals and collision-free grasp poses from these point clouds allows robots to manipulate delicate objects properly.
- **Terrain Mapping**: Survey aircraft and mapping drones capture overlapping RGB imagery along flight paths to reconstruct 3D Digital Elevation Models (DEMs) via multi-view stereo and Structure-from-Motion (SfM). Aviation Terrain Awareness and Warning Systems (TAWS) rely on these pre-computed elevation maps for midair obstacle and terrain avoidance.
- **Spatial Computing (VR, AR, XR)**: Headsets like the Apple Vision Pro and Meta Quest combine active IR ToF with outward-facing stereo tracking cameras to run real-time **Visual-Inertial Odometry (VIO)** and room meshing. Converting live depth frames into a low-latency triangle mesh allows virtual objects to be realistically blocked behind furniture and bounce off walls.
- **Mobile Photography**: Smartphones combine wide-angle sensors with iToF scanners to generate a per-frame depth map. Applying a spatially varying Gaussian blur kernel, where the blur radius scales proportionally with $\vert{}Z - Z_{\text{focus}}\vert{}$, simulates the shallow depth of a large-aperture DSLR lens.

# References
[1] D. Scharstein and R. Szeliski, "A taxonomy and evaluation of dense two-frame stereo correspondence algorithms," Int. J. Comput. Vis., vol. 47, no. 1–3, pp. 7–42, Apr. 2002.

[2] R. Horaud, M. Hansard, G. Evangelidis, and C. Ménier, "An overview of depth cameras and range scanners based on time-of-flight technologies," Mach. Vis. Appl., vol. 27, no. 7, pp. 1005–1020, Oct. 2016.

[3] R. Ranftl, A. Bochkovskiy, and V. Koltun, "Vision transformers for dense prediction," in Proc. IEEE/CVF Int. Conf. Comput. Vis. (ICCV), Oct. 2021, pp. 12179–12188.

[4] C. R. Qi, H. Su, K. Mo, and L. J. Guibas, "PointNet: Deep learning on point sets for 3D classification and segmentation," in Proc. IEEE Conf. Comput. Vis. Pattern Recognit. (CVPR), Jul. 2017, pp. 652–660.

[5] R. A. Newcombe et al., "KinectFusion: Real-time dense surface mapping and tracking," in Proc. 10th IEEE Int. Symp. Mixed and Augmented Reality (ISMAR), Oct. 2011, pp. 127–136.
