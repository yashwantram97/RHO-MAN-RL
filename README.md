# 🚗 RHO-MAN-RL: Autonomous Car Navigation with Deep Q-Learning

A reinforcement learning project that teaches a self-driving car to navigate through a Pac-Man style maze using Deep Q-Networks (DQN). This is an educational assignment designed to help students understand hyperparameter tuning in reinforcement learning.

## 📺 Demo Video

Watch the full walkthrough and demonstration on YouTube:
[![RHO-MAN-RL Demo](https://img.youtube.com/vi/5ptv3scXmsA/maxresdefault.jpg)](https://youtu.be/5ptv3scXmsA)

🔗 **Video Link:** https://youtu.be/5ptv3scXmsA

---

## 🎯 Project Overview

This project implements an autonomous car navigation system using Deep Q-Network (DQN) reinforcement learning. The car must learn to:
- Navigate through a maze-like environment
- Avoid obstacles (azure/blue walls)
- Reach multiple sequential targets
- Learn optimal paths through trial and error

### Key Features

- **Deep Q-Network (DQN)**: Neural network with 6 hidden layers for decision making
- **Prioritized Experience Replay**: Successful episodes are replayed more frequently
- **Multi-Target Navigation**: Sequential waypoint system
- **Real-time Visualization**: PyQt6-based GUI with live sensor data
- **7-Sensor System**: Detects obstacles at multiple angles (-45°, -30°, -15°, 0°, 15°, 30°, 45°)
- **Reward Chart**: Live tracking of learning progress
- **Custom Sprite**: Features a custom character (Rohan.png) or Pac-Man fallback

---

## 🛠️ Installation

### Prerequisites

- Python 3.11 or higher
- pip or uv package manager

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd RHO-MAN-RL
```

### Step 2: Install Dependencies

#### Option A: Using pip

```bash
pip install -r requirements.txt
```

#### Option B: Using uv (Recommended)

```bash
uv sync
```

### Required Packages

- `PyQt6` - GUI framework
- `numpy` - Numerical computations
- `torch` - Deep learning framework

---

## 🚀 How to Run

### Basic Usage

```bash
python rho-man.py
```

Or if using uv:

```bash
uv run rho-man.py
```

### Setting Up the Environment

1. **Load a Map** (Optional):
   - Click "📂 LOAD MAP" to load a custom PNG map
   - Or use the default `pocman-map.png`
   - White areas = drivable, Azure/Blue = obstacles

2. **Set Starting Position**:
   - Click anywhere on the map to place the car

3. **Set Target(s)**:
   - Left-click to add target waypoints (up to 8 different colors)
   - Right-click when done placing targets

4. **Start Training**:
   - Press **SPACE** or click "▶ START" to begin
   - Watch the car learn in real-time!

---

## 📚 Assignment Details

### The Challenge

This is an educational assignment where several hyperparameters have been **intentionally set to incorrect values**. Your task is to find and fix them!

### Parameters to Fix (marked with "FIX ME" comments)

#### 1. Physics Parameters
- **`SENSOR_DIST`** (Line 72): Currently `15` - Too short for proper obstacle detection
  - *Hint*: Should be 30-100 pixels for effective sensing

- **`SENSOR_ANGLE`** (Line 73): Currently `120` - May be too narrow
  - *Hint*: Consider 60-180 degrees for adequate coverage

- **`SPEED`** (Line 74): Currently `2` - Movement speed per step
  - *Hint*: Balance between fast learning and control

#### 2. Reinforcement Learning Hyperparameters

- **`BATCH_SIZE`** (Line 81): Currently `256`
  - *Hint*: Typically 32-512 for stability
  - Too small = unstable learning, Too large = slow training

- **`GAMMA`** (Line 84): Currently `0.95` - Discount factor
  - *Hint*: Usually 0.9-0.99
  - Too low = short-sighted decisions

- **`LR`** (Learning Rate, Line 88): Currently `0.005`
  - *Hint*: Usually 0.0001 to 0.01
  - Too high = unstable, Too low = slow learning

- **`TAU`** (Line 92): Currently `0.05` - Target network update rate
  - *Hint*: Usually 0.001 to 0.01
  - Too high = defeats purpose of target network

- **`EPSILON`** (Line 156): Starting exploration rate
  - *Hint*: Should start at 1.0 (100% exploration)

- **`MAX_CONSECUTIVE_CRASHES`** (Line 96): Currently `2`
  - *Hint*: Usually 2-10 before reset

### Success Criteria

✅ Car successfully learns to navigate without constant crashes  
✅ Reaches all targets in sequence  
✅ Learning curve shows improvement over time  
✅ Appropriate hyperparameter values with justification  

---

## 🎮 Controls & Interface

### Keyboard Shortcuts
- **SPACE**: Start/Pause training

### GUI Elements

#### Left Panel
- **▶ START/PAUSE**: Toggle training
- **↺ RESET ALL**: Clear everything and restart
- **📂 LOAD MAP**: Load custom map image
- **Reward History Chart**: Shows raw scores (blue) and moving average (gold)
- **Stats Display**: Current epsilon and reward
- **Logs Console**: Detailed training information

#### Right Panel
- **Map View**: Visual representation of the environment
- **Car (Rohan)**: Animated sprite showing current position
- **Sensors**: Green dots = clear path, Red dots = obstacle detected
- **Targets**: Pulsating colored circles (active target pulses faster)

---

## 🧠 Technical Architecture

### Neural Network Structure

```
Input Layer (9 neurons)
  ├─ 7 Sensor values (normalized brightness 0-1)
  ├─ Angle to target (normalized -1 to 1)
  └─ Distance to target (normalized 0-1)
  
Hidden Layers
  ├─ Dense(128) + ReLU
  ├─ Dense(256) + ReLU
  ├─ Dense(256) + ReLU
  ├─ Dense(512) + ReLU
  └─ Dense(256) + ReLU
  
Output Layer (4 neurons)
  └─ Q-values for [UP, DOWN, LEFT, RIGHT]
```

### Reward System

- **Base time penalty**: -0.1 per step (encourages efficiency)
- **Stationary penalty**: -2.0 per stationary step (prevents getting stuck)
- **Obstacle/boundary crash**: -100 (terminal state)
- **Target reached**: +100
- **Clear path bonus**: Up to +20 based on front sensor
- **Moving away penalty**: -10 if distance increases

### Learning Algorithm

1. **Experience Collection**: Store (state, action, reward, next_state, done) tuples
2. **Prioritized Replay**: Successful episodes (reward > 0) stored separately
3. **Adaptive Sampling**: Sample ratio adjusts based on success rate (30-70% priority)
4. **Soft Target Updates**: Target network updated using Polyak averaging (τ)
5. **ε-Greedy Exploration**: Epsilon decays from 1.0 to 0.001 (× 0.9995 per step)

---

## 📊 Understanding the Metrics

### Logs Output Example

```
🎯 Target 1 reached! Moving to target 2/3
ALL 3 TARGETS COMPLETED! (Scr: 450) | Mem: 1200P/800R (60.0%) | Sample: 54%P
CRASH (1/2) (Scr: -85) | Mem: 1200P/850R (58.5%) | Sample: 53%P
```

**Breakdown:**
- **Scr**: Total episode score
- **Mem**: Priority memory / Regular memory sizes
- **Percentage**: Ratio of successful experiences
- **Sample**: Percentage of batch sampled from priority buffer

### Reward Chart

- **Blue Line**: Raw episode scores (noisy but honest)
- **Gold Line**: 10-episode moving average (trend indicator)
- **Good Learning**: Gold line trends upward over time

---

## 🎨 Customization

### Creating Custom Maps

1. Create a PNG image (recommended: 800x800 pixels)
2. **White/Light areas** = Drivable space
3. **Azure/Blue areas** (RGB where B > 100, B > R, B > G) = Obstacles
4. Save and load via "📂 LOAD MAP"

### Modifying the Car Sprite

Replace `rohan.png` with your own image:
- Will be automatically scaled to circular avatar
- Falls back to Pac-Man sprite if not found

---

## 🐛 Troubleshooting

### Car keeps crashing immediately
- Increase `SENSOR_DIST` for better obstacle detection
- Decrease `SPEED` for more control
- Increase `EPSILON` for more exploration

### Learning is too slow
- Increase `BATCH_SIZE` for more stable updates
- Adjust `LR` (learning rate) upward carefully
- Check if `GAMMA` is too low (should be 0.95-0.99)

### Target network not stabilizing
- Decrease `TAU` for slower target updates
- Reduce `LR` to prevent overfitting

### Car doesn't explore enough
- Ensure `EPSILON` starts at 1.0
- Slow down epsilon decay (increase decay factor closer to 1.0)

---

## 📖 Learning Resources

### Reinforcement Learning Concepts
- **DQN Paper**: [Playing Atari with Deep Reinforcement Learning](https://arxiv.org/abs/1312.5602)
- **Experience Replay**: Prevents catastrophic forgetting
- **Target Networks**: Stabilizes Q-learning
- **Exploration vs Exploitation**: ε-greedy balances trying new actions vs using learned policy

### Hyperparameter Tuning Tips
1. Start with conservative values (small LR, high exploration)
2. Change one parameter at a time
3. Run multiple episodes to see trends
4. Watch the reward chart for stability vs improvement

---

## 🤝 Contributing

This is an educational project. Feel free to:
- Experiment with different architectures
- Add more sensor configurations
- Implement Double DQN or Dueling DQN
- Create challenging maps
- Share your best hyperparameter configurations!

---

## 📄 License

This project is for educational purposes. Feel free to use and modify for learning.

---

## 🙏 Credits

- **Nordic Theme**: Inspired by Nord color palette
- **PyQt6**: Cross-platform GUI framework
- **PyTorch**: Deep learning framework
- **Rohan Sprite**: Custom character artwork

---

## 📞 Support

If you encounter issues or have questions about the assignment:
1. Check the "FIX ME" comments in the code
2. Review the hints provided
3. Watch the demo video: https://youtu.be/5ptv3scXmsA
4. Experiment with parameters systematically

**Happy Learning! 🚗💨**

