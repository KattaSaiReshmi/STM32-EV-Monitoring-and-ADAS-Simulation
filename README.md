# STM32-EV-Monitoring-and-ADAS-Simulation
# Embedded EV Monitoring and ADAS Simulation

An embedded Electric Vehicle (EV) Monitoring and Advanced Driver Assistance System (ADAS) simulation developed using the **STM32F103C8T6 (Blue Pill)** microcontroller and Embedded C. The system combines vehicle-parameter monitoring with ultrasonic-based obstacle detection, collision alerts, blind-spot detection, and overspeed warnings.

## Project Overview

This project demonstrates an embedded vehicle-safety monitoring architecture. Three HC-SR04 ultrasonic sensors monitor the front, left, and right sides of the vehicle. The STM32 processes the sensor readings and generates alerts based on configurable safety thresholds.

Vehicle and ADAS status information is transmitted through UART for serial monitoring.

## Key Features

- **Forward Collision Warning:** Detects front obstacles and generates warning or critical alerts.
- **Blind-Spot Detection:** Monitors left and right obstacle distances with a vehicle-speed condition.
- **Overspeed Detection:** Generates an advisory when vehicle speed exceeds the configured limit.
- **Alarm Prioritization:** Supports four alarm levels: None, Advisory, Warning, and Critical.
- **Hysteresis-Based Alert Handling:** Uses separate counters to reduce rapid alert switching.
- **UART Communication:** Transmits vehicle and ADAS status for serial monitoring.
- **LED Indicators:** Uses GPIO outputs to indicate collision and blind-spot alerts.

## Hardware and Tools

| Component | Purpose |
|---|---|
| STM32F103C8T6 (Blue Pill) | Main microcontroller |
| 3 × HC-SR04 | Front, left, and right obstacle detection |
| PICSimLab | Microcontroller and sensor simulation |
| Virtual COM Port | Serial communication |
| UART (USART1) | Status transmission |
| Embedded C / STM32 HAL | Firmware development |

## Sensor Pin Configuration

| Sensor | TRIG | ECHO |
|---|---|---|
| Front HC-SR04 | PB0 | PB1 |
| Left HC-SR04 | PB2 | PB3 |
| Right HC-SR04 | PB4 | PB5 |

## ADAS Detection Thresholds

| Function | Configured condition |
|---|---|
| Collision warning | Front distance below 50 cm |
| Critical collision | Front distance below 20 cm |
| Blind-spot detection | Side distance below 30 cm |
| Blind-spot speed condition | Vehicle speed above 10 km/h |
| Overspeed alert | Vehicle speed above 120 km/h |
| Hysteresis | 3 samples before an inactive alert clears |

## Alarm Priority Levels

| Level | Value | Meaning |
|---|---:|---|
| None | 0 | No active alert |
| Advisory | 1 | Blind-spot or overspeed alert |
| Warning | 2 | Collision warning |
| Critical | 3 | Critical collision condition |

## System Architecture

1. The three ultrasonic sensors measure obstacle distances.
2. The STM32 reads the sensor measurements.
3. The ADAS module evaluates collision, blind-spot, and overspeed conditions.
4. Hysteresis counters help prevent rapid alert switching.
5. The alarm-priority logic selects the highest active alert.
6. LED indicators and UART status messages provide system feedback.

## UART Monitoring

The firmware uses USART1 at **115200 baud** to transmit vehicle and ADAS information, including:

- Vehicle speed, battery state of charge, torque, and motor temperature.
- Front, left, and right obstacle distances.
- Collision-warning state, blind-spot status, and alarm priority.

## Important Implementation Note

The current ADAS implementation reports predefined TTC values corresponding to the warning state; it does not calculate TTC dynamically from measured speed and distance. The configured TTC values are 3.0 seconds for warning, 1.0 second for critical, and 99.9 seconds for the safe state.

## Project Objective

To demonstrate how an embedded microcontroller can combine vehicle monitoring, ultrasonic obstacle sensing, and safety-alert logic in a simulated electric-vehicle environment.

## Technologies

`STM32` · `Embedded C` · `STM32 HAL` · `HC-SR04` · `UART` · `PICSimLab` · `GPIO` · `ADAS`
