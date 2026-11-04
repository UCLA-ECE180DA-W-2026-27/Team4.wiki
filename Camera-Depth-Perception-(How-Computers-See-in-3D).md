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



