# FOWT-TimeAveraged-Data

**Dataset for the manuscript:** *Platform-Motion Effects on Aero-Servo-Wake Dynamics of Floating Offshore Wind Turbines: A Torque and Pitch Control Perspective*

## Overview
This repository contains the time-averaged wake data for a Floating Offshore Wind Turbine (FOWT) under various platform motion states and wind speeds. These data were extracted to support the findings presented in the aforementioned manuscript, specifically the analyses of wake recovery, added turbulence intensity, and aerodynamic damping hysteresis loops.

## 1. Directory Structure
The data is organized by the inflow wind speed, under the following directories:
*   `8/` : Inflow wind speed of 8 m/s (Partial load region)
*   `11.4/` : Inflow wind speed of 11.4 m/s (Rated wind speed)
*   `18/` : Inflow wind speed of 18 m/s (Full load region)

Within each wind speed folder, the data is categorized by six degrees of freedom (6-DOF) platform motions and the controller states:
*   **Motion Types:** Fixed, Heave, Pitch, Roll, Surge, Sway, Yaw.
*   **Controller States:** `On` (Controller active, torque and pitch control engaged) and `Off` (Controller disabled).

## 2. File Naming Convention
Each CSV file represents the time-averaged wake data for a specific motion and controller state. The naming follows this pattern:
`[Motion_Type]-[Controller_State].csv`
*   *Example:* `Heave-off.csv` represents the time-averaged data for the Heave motion with the controller disabled.

## 3. Data Format and Columns
Each `.csv` file contains the extracted time-averaged velocity and turbulence statistics on a specific slice plane. The main columns include:
*   `Points:0`, `Points:1`, `Points:2`: X, Y, and Z coordinates of the mesh nodes.
*   `UMean:0`, `UMean:1`, `UMean:2`: Time-averaged velocity components (m/s).

## 4. Usage
These datasets can be used to reproduce the wake recovery profiles, added turbulence intensity, and hysteresis loop analyses presented in the manuscript. They can be visualized or post-processed using standard tools (e.g., Python, MATLAB, or ParaView).
