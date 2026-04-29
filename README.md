# Automated Cruise Control System using PID with 3D Visualization

## 🚀 Project Overview
This repository contains a **Closed-Loop Adaptive Cruise Control (ACC) System** designed in MATLAB/Simulink. The project demonstrates the application of **PID Control Theory** to regulate vehicle velocity while accounting for physical constraints and environmental disturbances.

The simulation is integrated with a **3D Unreal Engine environment**, providing high-fidelity visual validation of the controller's performance in real-time.

## 🛠️ Technical Specifications
* **Controller Tuning:** Parameters ($K_p, K_i, K_d$) were derived using the **MATLAB PID Tuner App**. This automated approach ensures optimal stability, balancing fast rise time with robust disturbance rejection through frequency-domain linearization.
* **Vehicle Plant:** Modeled as a first-order transfer function:
  $$G(s) = \frac{1}{1000s + 50}$$
  *(1000kg vehicle mass and 50 N·s/m damping/drag coefficient).*
* **Safety Logic:** A **Safety Interlock** allows for a manual brake override. This logic prioritizes user input, instantly disconnecting the PID command to ensure functional safety.
* **Visualization:** Utilizes the Simulink 3D Animation toolbox for real-time spatial feedback.

## 🎮 Interactive Simulation Features
The model is fully parametric, allowing users to stress-test the controller under various scenarios:
* **Dynamic Velocity Setpoints:** Manually adjust the target speed (default: 80 km/h) to observe transient response.
* **Variable Road Incline:** Modify the slope angle (0° to 45°) within the Road Dynamics block to evaluate the controller's ability to reject gravitational disturbances.
* **Manual Override:** Use the dashboard toggle switch to simulate braking and observe the immediate disengagement of the automated system.

## 📊 Performance & Results
The controller was optimized using the **MATLAB PID Tuner** to meet the following design requirements under a constant **20° incline**:

* **Rise Time ($t_r$):** ~4.1 seconds.
* **Peak Overshoot:** < 9%.
* **Settling Time ($t_s$):** ~18 seconds.
* **Steady-State Error:** 0 (Achieved via Integral action).

### **Quantitative Analysis**
To validate the system's stability, the following metrics were calculated from the Scope telemetry (Setpoint: 22.22 m/s, Peak: 24.2 m/s):

1. **Rise Time ($t_r$):** The system reaches the target velocity in **4.1s**, showing high responsiveness for a 1000kg plant.
2. **Peak Overshoot ($M_p$):** $$M_p = \frac{V_{peak} - V_{setpoint}}{V_{setpoint}} \times 100 = \frac{24.2 - 22.22}{22.22} \times 100 \approx 8.9\%$$
   *An overshoot under 10% ensures a balance between speed and passenger comfort.*
3. **Settling Time ($t_s$):** The response enters and stays within the 2% error band at **~18s**, confirming that the Integral term effectively rejects the ~3355 N gravitational disturbance.

### 📚 Full Technical Report
For a deep dive into the mathematical derivations, plant modeling, and the automated PID tuning methodology used in this project, please refer to the complete report:

👉 *[Download/View Technical Report (PDF)](Automatic20%Cruise20%Control20%System20%using20%PID20%with20%3D20%Visualization20%report.pdf)*

### 🚀 Getting Started
1. Clone this repository.
2. Open `ACC_Model.slx` in **MATLAB/Simulink** (R2021b or later).
3. Ensure the **Control System Toolbox** and **Simulink 3D Animation** are installed.
4. Run the simulation and interact with the dashboard blocks to observe the system's response.
