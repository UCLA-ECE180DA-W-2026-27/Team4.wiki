# Introduction
Camera depth perception (also known as computer stereo vision and range imaging) is how software can estimate the distance of objects relative to the face of the camera. Usually cameras capture scenes as two-dimensional arrays of color. In other words, cameras compress a 3D world onto a flat plane and disregard geometric depth. Computer vision systems recover depth by using principles from projective geometry, optics, and signal processing. The goal is to produce a depth map, an array where each pixel value represents distance.

## Passive Depth Sensing
Depth sensing can be done passively, which means that the camera relies only on ambient light without projecting any light itself on the scene.

### Stereo Vision
One method of passive sensing is stereo vision. Stereo vision tries to mimic human binocular vision. Specifically, stereo vision aims to capture a scene with two synchronized cameras separated by a fixed distance, b.

1. Epipolar Rectification: Images captured by the camera sensor are aligned horizontally so corresponding pixels across both sensors lie on the same horizontal line.
2. Disparity Estimation: The system matches identical features in the left and right image. The shift in horizontal pixels between the two views is the disparity (d).
3. Triangulation: Given the focal length(f), the distance (Z) is calculated using standard triangulation. 
Z = f*b/d

From the formula it can be noticed that disparity(d) is inversely proportional to depth. Nearby objects exhibit large horizontal shifts. 

One key limitation of stereo vision is that it struggles in textureless or uniform environments (like blank walls) because it is difficult to find distinct features to match between images.

### Monocular Depth Estimation
Unlike stereo vision systems monocular systems use only one RGB camera. Given the absence of a second camera the resulting 2D projection can be reached from an infinite number of object sizes and depths. There is no clean mathematical way to figure out the depth. Modern single camera systems use convolutional neural networks (CNNs) and vision transformers (ViTs) which are trained on large 3D datasets to infer depth through context. For example, knowing the rough dimensions of a car or a human. Monocular systems also use context like linear perspective, where there are converging parallel lines toward horizon vanishing points, and occlusion and texture gradients from foreground boundaries cutting off background textures.

## Active Depth Sensing

Unlike passive sensing active methods use their own light on their environment to calculate depth of the surfaces around them.

### Structured Light
Structured light systems project a known pattern of infrared light (which is invisible to the human eye) across a scene. When the pattern (which could be grids, stripes, or random speckles) lands on ambient surfaces they are distorted. An offset infrared sensor records these distorted patterns and calculates surface depth by comparing its deformed coordinates against a ground truth reference map of a flat surface. This technology is what powers many consumer depth cameras like XBox Kinect or Apple's Face ID.

### Time-of-Flight 
Another approach is using time-of-flight sensors. This approach determines distance by measuring the round-trip travel time of emitted light. Light is pulsed onto the scene and a special CMOS sensor array records the reflected photos according to the formula:
d = c*t/2

c is the speed of light, t is the elapsed round trip time, and d is the depth.

There are two main ways to implement a time-of-flight approach. One is Direct ToF where the total round-trip time of light pulses is measured. Another is indirect time-of-flight where a continous amplitude-modulated light wave is emitted. Depth is then calculated by evaluating the phase shift between the waveform that was transmitted versus the waveform reflected. 

# Applications
- Autonomous Vehicles: Self-driving platforms use stereo cameras and LiDAR/radar to construct depth maps to avoid obstacles and to plan paths.
- Robotics: Similar to autonomous vehicles, robots require accurate depth maps to interact with the world around them. For example, to grab something a robot needs to clearly distinguish between an object and the background. Robots would use depth maps for navigation (like Figure robots), tasks (like surgery with Intuitive surgery robots), and practically every vision based robot.
- Terrain Mapping: Satellite imagery like what Google Earth does relies heavily on proper depth sensing. Also, using these maps (for example in aviation contexts) requires knowing accurate depths to avoid obstacles in midair.
- VR, AR, and XR (spatial computing): Spatial computing headsets use stereo tracking and active depth sensors to generate real-time meshes of physical rooms and to create the magical user experience.
- Mobile Photography: Phones use depth maps to simulate physical lens apertures by blurring background pixels the further away they are


