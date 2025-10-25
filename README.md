# 🤖 AI Tic-Tac-Toe Robot (Elite EC612 + PyQt + Modbus TCP + RFID)

A fully interactive **human vs robot Tic-Tac-Toe system**, where an **Elite Robot EC612** uses an **electromagnetic gripper** and **RFID-based game board** to detect player moves and respond intelligently.  

The system was showcased live at **WETEX Dubai** on the **SAP Stand**, demonstrating seamless integration of **industrial robotics**, **AI logic**, and **real-time communication** through a custom **PyQt GUI**.

---

## 🧩 Project Overview

This project combines **robotics, embedded systems, and AI** to create an engaging, human-interactive game setup.  
A human player places an **X puck** on the board, and the robot responds by picking up an **O puck** using its **electromagnet** and placing it on the appropriate square.

The board contains **9 RFID readers** that detect where the human placed their puck, and the robot calculates its next move based on one of three AI difficulty levels — *Easy*, *Intermediate*, and *Difficult*.

---

## ⚙️ System Architecture

### 🦾 Hardware Components

| Component | Description |
|------------|--------------|
| **Robot** | Elite EC612 (6-axis industrial robot) |
| **End Effector** | Custom-built **electromagnet** for picking and placing O pucks |
| **Game Board** | 3×3 grid with **9 RFID readers** to detect puck placement |
| **Pucks** | 5 × X pucks and 5 × O pucks (each embedded with RFID tags) |
| **Controller PC** | Runs the PyQt GUI and AI logic |
| **Controller Backend** | Controllino PLC, Arduino|
| **Communication** | **Modbus TCP** between PC and robot controller |
| **Power & I/O** | Custom wiring for electromagnet and RFID system |

---

## 💻 Software Components

| Component | Description |
|------------|--------------|
| **PyQt GUI Application** | Interface for selecting game mode, monitoring status, and visualizing moves |
| **Modbus TCP Layer** | Real-time communication between PC and robot |
| **Robot Motion Program** | Written on the EC612 Teach Pendant; handles movement sequences, pickup, and placement |
| **RFID Reader Module** | Reads puck positions and sends data to the GUI |
| **Game AI Logic** | Implements strategy for *Easy*, *Intermediate*, and *Difficult* difficulty levels |

---

## 🧠 Game Flow

1. The **human** places an **X puck** on the board.  
2. The **RFID reader array** detects the cell where the X puck is placed.  
3. The **application** updates the board state and calculates the robot’s next move.  
4. The **robot** receives the move via **Modbus TCP**.  
5. The **electromagnet** picks up an **O puck** and places it in the chosen cell.  
6. Steps repeat until there’s a **win**, **loss**, or **draw**.  
7. The **GUI** displays the final result and offers replay options.

---

## 🖥️ Graphical User Interface (PyQt)

- Difficulty modes: *Easy*, *Intermediate*, *Difficult*  
- Live robot and game status updates  
- Board visualization with move indicators  
- Start / Reset / Replay controls  
- Connection & RFID status monitoring  

📸 *GUI Preview:*  
![GUI Screenshot](images/gui.png)

---

## 🌐 Communication Protocol

- **Protocol:** Modbus TCP  
- **PC Role:** Master  
- **Robot Role:** Slave  
- **Data:** Board coordinates, control flags, game state  
- **Cycle Time:** Continuous polling for smooth synchronization  

---

## 🔌 Electrical Design

- 9 × RFID readers connected to a microcontroller  
- Electromagnet controlled via relay switch  
- Ethernet connection between PC and robot controller  
- Separate power rails for safety isolation  
- Emergency stop integrated for robot power cutoff  

📊 *System Diagram:*  
![Electrical Diagram](images/electrical_diagram.png)

---

## 🧾 Technical Highlights

✅ RFID-based **puck detection system**  
✅ Real-time **Modbus TCP** communication  
✅ **Electromagnetic gripper** for object manipulation  
✅ Intelligent **AI move decision engine**  
✅ **PyQt5 GUI** for user interaction  
✅ Demonstrated at **WETEX Dubai** on **SAP Stand**

---

## 🚀 Demonstration

**Event:** WETEX Dubai  
**Location:** SAP Stand  
**Role:** Full System Developer — robot programming, GUI development, and electrical integration  
**Description:** Visitors played Tic-Tac-Toe by placing X pucks; the robot intelligently responded with O moves.  

🎥 *Demo Video:*  
[![Watch Demo](images/demo_thumbnail.png)](https://vimeo.com/1130453448?share=copy&fl=sv&fe=ci)
[![Watch Demo](images/demo_thumbnail.png)](https://vimeo.com/1130453433?share=copy&fl=sv&fe=ci)
---

## 📁 Repository Structure

