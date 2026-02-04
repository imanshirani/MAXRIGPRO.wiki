# 🎬 Batch Retargeting System

The Batch Retargeter allows you to map animation data from external sources (FBX/BVH) to the clean rig created by MAXRIG PRO.

### Key Features:
* **Auto-Guess**: Automatically maps bones based on internal synonym logic (e.g., mapping "L_UpperArm" to "LeftArm").
* **Fix Arms**: A utility to instantly rotate A-pose arms (+85 degrees) to match a standard T-pose.
* **Reference Frame**: Inserts a "Frame 0" T-pose to ensure clean linking before the animation begins.
* **Link Rig**: Creates Orientation Constraints between the source data and your standard rig.