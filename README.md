<h1 align="center">AJ Ahmadi</h1>
<p align="center">
  Computer + Biomedical Engineering @ Georgia Tech &nbsp;·&nbsp; working toward surgical robotics
</p>

---

I build systems that sit where software meets the body and the physical world: computer vision driving actuators, biosignals turned into decisions, and the measurement work needed to know whether any of it actually works. I care about reporting the number that holds up under the honest test, not the one that looks best.

## Featured projects

### 🫁 [BreathComm](https://github.com/AJAhmadi26/BreathComm) — breath-coded communication from wearable sensors
*Team project · Python, PyQt5, NumPy/SciPy, scikit-learn, Arduino*

A wearable interface that lets someone "say" one of eight words (YES, NO, HELP, WATER, …) by breathing a three-breath pattern, aimed at patients who keep voluntary breathing after losing speech and movement. Words are decoded from a respiratory belt and surface EMG using per-participant breath templates and a late-fusion hybrid model whose sensor weighting is learned by nested cross-validation. Evaluated with leave-one-round-out testing across 17 participants (408 held-out words per sensor setup).

### 🔐 [Face-Verified Door Latch Controller](https://github.com/AJAhmadi26/face-detection-gated-latch-controller) — computer vision to a physical lock
*Python, OpenCV, Arduino, serial communication, SolidWorks*

A camera-to-latch system that unlocks a door for an authorized face and stays locked for everyone else. Recognition runs on a live camera feed in Python and OpenCV, with its accept threshold tuned against measured false-accept and false-reject rates. The latch is a rack-and-pinion mechanism I designed in SolidWorks, sized from force calculations and validated by characterizing the actuator against the design. Connecting the two is a serial protocol with the Arduino that tracks the latch's real state at every step, so a recognition result only becomes motion when the hardware confirms it, and any failure leaves the door locked.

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
