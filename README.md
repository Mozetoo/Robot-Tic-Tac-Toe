# 🤖 AI Tic-Tac-Toe Robot  
### *(Elite EC612 + PyQt + Modbus TCP + RFID)*

A fully interactive **Human vs Robot Tic-Tac-Toe system**, where an **Elite Robot EC612** uses an **electromagnetic gripper** and an **RFID-based game board** to detect player moves and respond intelligently.  

This system was **showcased live at WETEX Dubai** on the **SAP Stand**, demonstrating the seamless integration of **industrial robotics**, **AI logic**, and **real-time communication** via a custom **PyQt GUI**.

---

## 🧩 Project Overview

This project blends **robotics**, **embedded systems**, and **AI** to create an engaging human-interactive gaming experience.

A human player places an **X puck** on the board, and the robot responds by picking an **O puck** using its **electromagnet** and placing it in the appropriate cell.

The board features **9 RFID readers** that detect puck placements. Based on the current state, the AI calculates the robot’s next move according to the selected difficulty:  
🟢 *Easy*, 🟡 *Intermediate*, 🔴 *Difficult*.

---

## ⚙️ System Architecture

### 🦾 Hardware Components

| Component | Description |
|------------|--------------|
| **Robot** | Elite EC612 (6-axis industrial robot) |
| **End Effector** | Custom-built **electromagnet** for O puck manipulation |
| **Game Board** | 3×3 grid with **9 RFID readers** |
| **Pucks** | 5 × X pucks and 5 × O pucks (each with embedded RFID tags) |
| **Controller PC** | Runs PyQt GUI and AI logic |
| **Controller Backend** | Controllino PLC / Arduino microcontroller |
| **Communication** | **Modbus TCP** between PC and robot controller |
| **Power & I/O** | Custom wiring for electromagnet and RFID array |

---

## 💻 Software Components

| Component | Description |
|------------|--------------|
| **PyQt GUI Application** | Provides user interface for game control, difficulty selection, and status monitoring |
| **Modbus TCP Layer** | Handles communication between the PC and robot controller |
| **Robot Motion Program** | Runs on the EC612 Teach Pendant; defines pick-and-place motion routines |
| **RFID Reader Module** | Detects human puck placements and updates game state |
| **Game AI Logic** | Implements strategies for *Easy*, *Intermediate*, and *Difficult* levels |

---

## 🧠 Game Flow

1. **Human** places an **X puck** on the board.  
2. **RFID system** detects the puck position.  
3. **GUI** updates the board and runs the **AI logic** to calculate the robot’s move.  
4. **Robot** receives coordinates via **Modbus TCP**.  
5. **Electromagnet** picks up an **O puck** and places it in the target cell.  
6. Steps repeat until there’s a **win**, **loss**, or **draw**.  
7. **GUI** displays the final result and allows replay/reset.

---

## 🖥️ Graphical User Interface (PyQt)

- 🎮 Difficulty modes: *Easy*, *Intermediate*, *Difficult*  
- 📡 Real-time robot and RFID status updates  
- 🧩 Live board visualization  
- 🔁 Start / Reset / Replay controls  
- 🔌 Connection indicators and Modbus communication logs  

### 📸 GUI Previews

**Human Move**
![Human Move](https://github.com/Mozetoo/Files/blob/main/brand-assets/TIC-TAC-TOE/HUMAN.png)

**Robot Move**
![Robot Move](https://github.com/Mozetoo/Files/blob/main/brand-assets/TIC-TAC-TOE/ROBOT.png)

**Game Win**
![Game Win](https://github.com/Mozetoo/Files/blob/main/brand-assets/TIC-TAC-TOE/WIN.png)

---

## 🌐 Communication Protocol

| Parameter | Description |
|------------|--------------|
| **Protocol** | Modbus TCP |
| **PC Role** | Master |
| **Robot Role** | Slave |
| **Data Exchanged** | Board coordinates, control flags, and game states |
| **Cycle Time** | Continuous polling for smooth synchronization |

---

## 🔌 Electrical Design

- 9 × RFID readers connected to a microcontroller  
- Electromagnet and LEDs controlled via relay switch  
- Ethernet link between PC and robot controller  
- Separate power rails for isolation and safety  
- Integrated **Emergency Stop** for robot power cutoff  

---

## 🧾 Technical Highlights

✅ RFID-based **puck detection system**  
✅ Real-time **Modbus TCP** communication  
✅ **Electromagnetic gripper** for robotic manipulation  
✅ Intelligent **AI move decision engine**  
✅ Interactive **PyQt5 GUI**  
✅ Live demonstration at **WETEX Dubai (SAP Stand)**  

---

## 🚀 Live Demonstration

**Event:** WETEX Dubai  
**Location:** SAP Stand  
**Role:** *Full System Developer*  
— Responsible for **robot programming**, **GUI development**, and **electrical integration**  

### 🎥 Demo Videos
- [🎬 Watch Demo 1](https://vimeo.com/1130453448?share=copy&fl=sv&fe=ci)  
- [🎬 Watch Demo 2](https://vimeo.com/1130453433?share=copy&fl=sv&fe=ci)

---

## 📁 Repository Structure

