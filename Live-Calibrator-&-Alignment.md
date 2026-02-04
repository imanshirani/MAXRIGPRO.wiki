# 🛠 Live Calibrator & Alignment

One of the biggest challenges in character pipelines is inconsistent bone orientations between different FBX sources. The **Live Calibrator** provides a visual mathematical solution.

### How it Works:
* **The Pink Ghost**: Represents your current FBX bone's orientation.
* **The Blue Reference**: Represents the "Ideal" direction calculated from the skeleton hierarchy.

### Step-by-Step Calibration:
1. Select the bone alias from the list in the Calibrator dialog.
2. Align the Pink Ghost's axes with the Blue Reference using standard Max rotation tools.
3. Click **"GET MATRIX"** to calculate the delta rotation.
4. The matrix is automatically copied to your clipboard—simply paste it into the **Mapping Editor**.