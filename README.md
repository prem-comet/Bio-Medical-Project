ECG Signal Acquisition and Processing System

📌 Objective
To acquire, process, and display ECG signals using the L1, L2, and L3 limb lead system.

🛠️ Components
Op-Amps

Breadboard

Resistors

Capacitors

Electrodes

Digital Storage Oscilloscope (DSO)

⚙️ Methodology
Step 1: Signal Acquisition
ECG signals are acquired using the L1, L2, and L3 lead system.

Electrodes are attached to the body in specific configurations to measure potential differences.

Step 2: Amplification
Weak ECG signals are amplified using an instrumentation amplifier built with op-amps.

Ensures signal strength is sufficient for processing and display.

Step 3: Noise Removal
Band-Pass Filtering is applied:

Low-Pass Filter (LPF): Removes high-frequency noise (e.g., power-line interference).

High-Pass Filter (HPF): Removes low-frequency noise (e.g., baseline wander).

Combined to form a Band-Pass Filter (BPF).

Step 4: Signal Display
The processed ECG signal is displayed on a Digital Storage Oscilloscope (DSO) for visualization.

🚀 Future Enhancements:-

Integration with microcontrollers for real-time digital display.

Implement digital filtering for more precision.

Wireless ECG monitoring and data logging.

Store ECG data on a cloud server for access by healthcare professionals.

Use machine learning algorithms to detect arrhythmias or other cardiac abnormalities.

Signal processing via software for enhanced analysis.
