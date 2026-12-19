<h1 align="center">AJ Ahmadi</h1>
<p align="center">
  Biomedical + Computer Engineering @ Georgia Tech &nbsp;·&nbsp; working toward surgical robotics
</p>

---

I build systems that sit where software meets the body and the physical world: computer vision driving actuators, biosignals turned into decisions, and the measurement work needed to know whether any of it actually works. I care about reporting the number that holds up under the honest test, not the one that looks best.

## Featured projects

### 🫁 [BreathComm](https://github.com/AJAhmadi26/BreathComm) — breath-coded communication from wearable sensors
*Team project, BMED 3110 · Python, PyQt5, NumPy/SciPy, scikit-learn, Arduino*

A wearable interface that lets someone "say" one of eight words (YES, NO, HELP, WATER, …) by breathing a three-breath pattern, aimed at patients who keep voluntary breathing after losing speech and movement. Words are decoded from a respiratory belt and surface EMG using per-participant breath templates and a late-fusion hybrid model whose sensor weighting is learned by nested cross-validation. Evaluated with leave-one-round-out testing across 17 participants (408 held-out words per sensor setup).

### 🔐 [Face-Verified Door Latch Controller](https://github.com/AJAhmadi26/face-detection-gated-latch-controller) — computer vision to a physical lock
*Python, OpenCV, Arduino (serial), SolidWorks*

End-to-end system that verifies a face on camera and drives a rack-and-pinion latch through an Arduino. Built around composition (`VideoSource`, `FaceRecognizer`, `LatchController`, `AccessLogger`) so each stage can be tested and swapped independently, with Python as the single source of truth over a bidirectional serial link and a fail-secure state machine. Includes actuator characterization that separated effective pitch radius from mesh-lash take-up, and a measured verdict that the original servo couldn't carry a real door latch.

### 🫀 [ECG Arrhythmia Classifier](https://github.com/AJAhmadi26/ECG-Deep-Learning-Project) — biosignals as images
*fastai, PyTorch (ResNet-34), MIT-BIH, Hugging Face Spaces*

Classifies heartbeats by encoding ECG windows as images (vertical position for amplitude, rank-normalized color) and fine-tuning ResNet-34. Evaluated under both an intra-patient split (98.9% accuracy) and the standard inter-patient split (74.7%), with the inter-patient number treated as the real one because it reflects performance on a patient the model has never seen.

## Currently working on

- **RoboNav (Georgia Tech)** — ROS 2 software: dead reckoning, EKF, and lidar loop closure on an iSAM2 SLAM backend
- **Factor graphs from scratch** — building the machinery behind SLAM backends to understand it, not just call it
- **C++ robot stack** — a full stack written from the ground up and tested in NVIDIA Isaac simulation

## Toolbox

- **Languages:** Python · C++ · MATLAB · Java
- **ML / CV:** PyTorch · fastai · scikit-learn · OpenCV
- **Robotics / embedded:** ROS 2 · Arduino · serial protocols · SolidWorks
- **Signals:** filtering, envelope extraction, template matching, cross-validation design
