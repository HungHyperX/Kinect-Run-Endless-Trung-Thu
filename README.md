# 🌕 Kinect Run – Endless Runner | Trung Thu Edition

\<p align="center">   \<strong>An immersive motion-controlled endless runner game powered by Microsoft Kinect and Unity.\</strong> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Unity-6000.0.55f1-black?logo=unity](https://img.shields.io/badge/Unity-6000.0.55f1-black?logo=unity)" alt="Unity"/>   \<img src="[https://img.shields.io/badge/Language-C%23-239120?logo=csharp](https://img.shields.io/badge/Language-C%23-239120?logo=csharp)" alt="C#"/>   \<img src="[https://img.shields.io/badge/Platform-Windows-blue?logo=windows](https://img.shields.io/badge/Platform-Windows-blue?logo=windows)" alt="Windows"/>   \<img src="[https://img.shields.io/badge/Input-Microsoft%20Kinect-purple](https://img.shields.io/badge/Input-Microsoft%20Kinect-purple)" alt="Kinect"/>   \<img src="[https://img.shields.io/badge/Render%20Pipeline-URP-green](https://img.shields.io/badge/Render%20Pipeline-URP-green)" alt="URP"/> \</p>

---

## 📖 Overview

**Kinect Run – Endless Runner** is an interactive 3D endless runner game developed with Unity, featuring a traditional Mid-Autumn Festival (Trung Thu) theme.

Instead of relying entirely on a keyboard or controller, the game uses **Microsoft Kinect motion tracking** to recognize the player's body movements and translate them into in-game actions.

Players can move between lanes, jump over obstacles, and collect items through natural body gestures, creating an engaging and immersive interactive gaming experience.

The project combines real-time skeletal tracking, gesture recognition, 3D gameplay mechanics, animation systems, and interactive UI elements.

## 🎮 Demo

**Video Demonstration:** [Watch Kinect Run – Endless Runner (Facebook)](https://www.facebook.com/share/v/1MNhrC4UnS/)

## ✨ Key Features

### 1. Motion-Based Controls

- Real-time body tracking using Microsoft Kinect.
- Automatic detection of the nearest tracked player.
- Body position tracking for horizontal movement.
- Gesture recognition for jumping and rolling.
- Initial body calibration to establish reference positions.
- Hand-raising gesture to start the game.

### 2. Endless Runner Gameplay

- Three-lane movement system: Left, Center, and Right.
- Jump and roll mechanics.
- Dynamic obstacle spawning.
- Collectible items with different scoring values.
- Randomized item selection using weighted probabilities.
- Increasing game speed as the countdown progresses.
- Collision detection and temporary movement stun effects.

### 3. Scoring & Progression

- Real-time score tracking.
- Persistent highest-score storage using Unity PlayerPrefs.
- Countdown-based gameplay.
- Victory and game-over states.
- Bonus time rewards from special collectible items.

### 4. Visual & Audio Experience

- 3D character animations controlled through Animator.
- Dynamic camera following system.
- Animated UI elements using DOTween.
- Background music and sound effects.
- Particle effects for collectible interactions.

## 🛠️ Tech Stack

| Technology                      | Purpose                              |
| ------------------------------- | ------------------------------------ |
| Unity 6                         | Game development engine              |
| C#                              | Gameplay and interaction programming |
| Microsoft Kinect SDK            | Body tracking and skeletal data      |
| Kinect for Windows API          | Accessing Kinect sensor data         |
| Universal Render Pipeline (URP) | 3D rendering                         |
| DOTween                         | UI and object animations             |
| TextMeshPro                     | User interface text                  |
| Unity Animator                  | Character animation                  |
| Unity PlayerPrefs               | Local score persistence              |

## 🏗️ System Architecture

The project is organized into several core systems:

```text
Kinect Sensor
     |
     v
KinectManager
     |
     v
KinectController
     |
     +----------------------+
     |                      |
     v                      v
Body Tracking         Gesture Detection
     |                      |
     +----------+-----------+
                |
                v
         PlayerController
                |
                v
           GameManager
                |
       +--------+--------+
       |        |        |
       v        v        v
    Scoring   Spawning   Game State
       |        |        |
       +--------+--------+
                |
                v
           UIController
```

### Core Components

| Component        | Responsibility                                                 |
| ---------------- | -------------------------------------------------------------- |
| KinectManager    | Initializes the Kinect sensor and retrieves body tracking data |
| KinectController | Processes skeletal data and recognizes player gestures         |
| PlayerController | Controls player movement, jumping, rolling, and collisions     |
| GameManager      | Manages game states, scoring, timers, and object spawning      |
| ItemSpawner      | Handles collectible object spawning and pooling                |
| EnemySpawner     | Handles obstacle spawning and pooling                          |
| UIController     | Updates game UI, score, timer, and game-over screens           |
| AudioManager     | Controls background music and sound effects                    |

## 🕹️ Controls

### Kinect Motion Controls

| Player Movement | Body Gesture                          |
| --------------- | ------------------------------------- |
| Move Left       | Move body to the left                 |
| Move Right      | Move body to the right                |
| Move Center     | Return body to the center             |
| Jump            | Raise body vertically                 |
| Roll            | Lower body / crouch                   |
| Start Game      | Raise right hand above right shoulder |

**Note:** The game performs an initial body calibration before enabling jump and roll recognition.

### Keyboard Controls

For development and testing without Kinect:

| Key | Action     |
| --- | ---------- |
| A   | Move Left  |
| D   | Move Right |
| W   | Jump       |
| S   | Roll       |

## 📂 Project Structure

```text
Kinect-Run-Endless-Trung-Thu/
│
├── Assets/
│   │
│   ├── Kinect Package/
│   │   ├── KinectController.cs
│   │   ├── KinectManager.cs
│   │   ├── KinectView.cs
│   │   └── Scripts/
│   │       ├── BodySourceManager.cs
│   │       ├── BodySourceView.cs
│   │       ├── ColorSourceManager.cs
│   │       ├── DepthSourceManager.cs
│   │       └── MultiSourceManager.cs
│   │
│   ├── _Main/
│   │   └── Scripts/
│   │       ├── Core/
│   │       │   ├── GameManager.cs
│   │       │   ├── PlayerController.cs
│   │       │   ├── UIController.cs
│   │       │   ├── Item.cs
│   │       │   ├── EnemyController.cs
│   │       │   └── ElementSO.cs
│   │       │
│   │       ├── Spawn/
│   │       │   ├── ItemHor.cs
│   │       │   └── ItemVer.cs
│   │       │
│   │       └── Utilities/
│   │
│   ├── AudioManager.cs
│   ├── CameraFollow.cs
│   ├── EnemyMover.cs
│   ├── EnemyDropOnNear.cs
│   └── ...
│
├── Packages/
│   └── manifest.json
│
├── ProjectSettings/
│   └── ProjectVersion.txt
│
├── .gitignore
└── README.md
```

## ⚙️ Installation & Setup

### Prerequisites

Before running the project, make sure you have:

- Unity Hub.
- Unity Editor **6000.0.55f1**.
- Microsoft Kinect for Windows v2 sensor.
- Kinect for Windows SDK 2.0 and the required runtime/drivers.
- A Windows PC with a compatible USB 3.0 connection.
- Kinect sensor power adapter.

### 1. Clone the Repository

```bash
git clone https://github.com/HungHyperX/Kinect-Run-Endless-Trung-Thu.git
```

### 2. Open the Project

1. Launch Unity Hub.
2. Select **Add Project from Disk**.
3. Navigate to the cloned repository.
4. Open the project using Unity 6000.0.55f1.
5. Allow Unity to import assets and resolve packages.

### 3. Connect Microsoft Kinect

1. Install Kinect for Windows SDK 2.0.
2. Connect the Kinect sensor to your PC.
3. Verify that the sensor is detected by Windows.
4. Make sure the Kinect runtime is available.
5. Open the project in Unity.

### 4. Configure the Scene

Before running the game, verify that:

- KinectManager is assigned correctly.
- KinectController references the KinectManager.
- PlayerController references the required character components.
- GameManager references the player and spawning systems.
- UIController has its UI references assigned.
- AudioManager has the required audio clips configured.

### 5. Run the Game

Open the configured gameplay scene in Unity and press **Play**.

Raise your right hand to start the game after Kinect detects your body.

## 🧠 Technical Highlights

Some of the key implementation concepts demonstrated in this project include:

- **Real-time skeletal tracking:** Retrieving and processing Kinect body joint coordinates.
- **Gesture recognition:** Using body position thresholds and calibrated reference values to identify player actions.
- **Object pooling:** Reusing collectible and enemy objects to reduce unnecessary instantiation.
- **Weighted random spawning:** Controlling collectible appearance probabilities through configurable spawn weights.
- **Game state management:** Handling game progression, timers, scoring, and end-game conditions.
- **Animation integration:** Connecting player actions with Unity Animator parameters and triggers.
- **Procedural gameplay elements:** Dynamically generating obstacles and collectibles during gameplay.

## 🚀 Future Improvements

Potential improvements for future development:

- Support multiple simultaneous Kinect players.
- Improve gesture recognition stability and calibration.
- Add additional gameplay environments and obstacle patterns.
- Introduce more collectible types and power-ups.
- Add online leaderboards and score synchronization.
- Improve performance and sensor tracking reliability.

## 👨‍💻 Author

**HungHyperX**

- GitHub: [@HungHyperX](https://github.com/HungHyperX)
- Project: [Kinect Run – Endless Runner](https://github.com/HungHyperX/Kinect-Run-Endless-Trung-Thu)

---

\<p align="center">
&#x20; \<strong>Made with Unity, C#, and Microsoft Kinect.\</strong>
&#x20; \<br/>
&#x20; 🌕 Bringing the spirit of Mid-Autumn Festival into an interactive gaming experience!
\</p>
