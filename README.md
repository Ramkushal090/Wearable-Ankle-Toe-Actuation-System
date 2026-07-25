# Design of a Wearable Ankle-Toe Robotic Actuation System for Lower-Limb Conditioning

This repository contains the implementation, experimental data, analysis results, and supplementary material for the paper:

> **Design of a Wearable Ankle-Toe Robotic Actuation System for Lower-Limb Conditioning**

**Accepted at IEEE International Conference on Body Sensor Networks (BSN), 2026.**

---

## Overview

This work presents a wearable robotic platform for coordinated ankle and toe actuation intended for localized lower-limb conditioning. The system combines electromechanical hardware, embedded control, and wearable architecture to generate programmable ankle dorsiflexion, plantarflexion, and individual toe-curling motions.

The prototype consists of:

- Arduino Uno based embedded controller
- Two NEMA 17 stepper motors for ankle actuation
- Two A4988 stepper motor drivers
- Four SG90 servo motors for toe actuation
- One MG995 servo motor for hallux (big toe) actuation
- Thread-and-pulley transmission mechanism
- Adjustable wearable support structure

The repository includes the Arduino implementation, experimental datasets, analysis figures, and reviewer feedback associated with the work.

---

# Repository Structure

```text
.
│
├── Arduino_codes/
│   ├── ankle.ino
│   │      Arduino program for ankle actuation
│   │
│   └── toes.ino
│          Arduino program for toe actuation
│
├── Data/
│   ├── ankle_rom_current_data.xlsx
│   │      Experimental ankle ROM and current measurements
│   │
│   ├── toe_rom_current_data.xlsx
│   │      Experimental toe ROM and current measurements
│   │
│   ├── repeatability_template.xlsx
│   │      Repeatability analysis dataset
│   │
│   └── power_consumption_template.xlsx
│          Power consumption measurements
│
├── Experimental_analysis/
│   ├── Figure_2.png
│   ├── Figure_3.png
│   ├── Figure_4.png
│   ├── Figure_5.png
│   ├── Figure_6.png
│   ├── Figure_7.png
│   ├── Figure_8.png
│   ├── Figure_9.png
│   └── Figure_10.png
│          Figures generated from the experimental analysis
│
├── Reviews/
│      Conference review comments and revision history
│
├── layout.pdf
│      Mechanical layout of the wearable device
│
└── README.md
```

---

# Experimental Evaluation

The repository contains the datasets used to evaluate the wearable robotic system through:

- Range of Motion (ROM) characterization
- Repeatability analysis
- Power consumption analysis
- Current measurement analysis
- Wearability assessment

The processed figures included in the paper are available in the **Experimental_analysis** directory.

---

# Hardware Components

- Arduino Uno
- 2 × NEMA 17 Stepper Motors
- 2 × A4988 Stepper Motor Drivers
- 4 × SG90 Servo Motors
- 1 × MG995 Servo Motor
- External 12 V Power Supply
- External 6 V Power Supply
- External 5 V Power Supply
- Thread-and-Pulley Toe Actuation Mechanism
- Adjustable Velcro Straps
- 3D Printed Wearable Structure

---

# Software Requirements

- Arduino IDE
- Microsoft Excel (for viewing datasets)

---

# Citation

If you find this repository useful in your research, please cite:

```bibtex
@inproceedings{Bachhu2026Wearable,
  title={Design of a Wearable Ankle-Toe Robotic Actuation System for Lower-Limb Conditioning},
  author={Ramkushal Bachhu and Shudharshan Ashok Kumar and Madhav Rao},
  booktitle={IEEE International Conference on Body Sensor Networks (BSN)},
  year={2026}
}
```

---

# Authors

**Ramkushal Bachhu**  
International Institute of Information Technology Bangalore

**Shudharshan Ashok Kumar**  
International Institute of Information Technology Bangalore

**Madhav Rao**  
International Institute of Information Technology Bangalore

---

# License

This repository is intended for academic and research purposes. If you use this work in your research, please cite the associated publication.
