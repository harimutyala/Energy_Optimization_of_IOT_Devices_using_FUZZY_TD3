# Energy-Efficient Task Offloading and Resource Allocation in IoT-MEC Networks Using a Fuzzy-Guided TD3 Framework

## 📌 Project Overview

The rapid growth of Internet of Things (IoT) devices has increased the demand for efficient task processing. However, IoT devices face several limitations, including restricted battery capacity, computational resources, and network constraints.

Mobile Edge Computing (MEC) addresses these challenges by bringing computational resources closer to IoT devices, reducing dependence on remote cloud servers.

This project proposes a **Fuzzy-Guided Twin Delayed Deep Deterministic Policy Gradient (TD3)** framework for energy-efficient task offloading and resource allocation in IoT-MEC networks.

The proposed framework integrates Fuzzy Logic with TD3 to provide energy-aware guidance based on device energy levels, task queue conditions, and wireless channel quality.

The system evaluates three reinforcement learning approaches:

- Deep Deterministic Policy Gradient (DDPG)
- Twin Delayed Deep Deterministic Policy Gradient (TD3)
- Fuzzy-Guided TD3

The main objective is to study and improve the balance between energy consumption, processing delay, and task execution performance under different IoT workload conditions.

---

## 🎯 Project Objectives

- Develop a simulation environment for IoT-MEC networks.
- Model IoT task generation, local computation, and MEC offloading.
- Implement DDPG and TD3 reinforcement learning algorithms.
- Integrate Fuzzy Logic with TD3 for energy-aware decision guidance.
- Optimize task offloading and resource allocation decisions.
- Evaluate energy consumption and processing delay.
- Compare the performance of DDPG, TD3, and Fuzzy-TD3.
- Analyse system performance under low, medium, and high workloads.

---

## 🏗️ System Architecture

The proposed framework consists of the following major components:

### 1. IoT Device Layer

Simulates IoT devices and their computational requirements.

The environment considers:
- Device energy levels
- Task generation
- Task queue conditions
- Local processing constraints

### 2. Mobile Edge Computing Layer

Models edge computing resources responsible for processing offloaded tasks.

It considers:
- Task offloading
- Wireless channel conditions
- Transmission energy
- Processing delay
- Resource allocation

### 3. Reinforcement Learning Agent

Three approaches are implemented for comparative evaluation:

**DDPG:** Uses actor-critic networks for continuous control decisions.

**TD3:** Uses twin critic networks, delayed policy updates, and target policy smoothing to improve learning stability.

**Fuzzy-TD3:** Integrates fuzzy decision-making with TD3 to provide context-aware guidance for energy-related resource allocation decisions.

### 4. Fuzzy Logic Controller

The fuzzy controller considers network conditions such as:

- Device energy
- Task queue conditions
- Wireless channel quality

It generates energy-aware guidance for the reinforcement learning framework.

### 5. Performance Evaluation

The system evaluates the algorithms using:

- Training reward
- Average energy consumption
- Average processing delay
- Task completion performance
- Training stability

---

## ⚙️ Proposed Methodology

The project follows the workflow below:

1. Generate IoT computational tasks.
2. Initialize the IoT-MEC simulation environment.
3. Observe the current system state, including energy, queue, and channel conditions.
4. Generate resource allocation decisions using the reinforcement learning agent.
5. Apply fuzzy guidance in the Fuzzy-TD3 approach.
6. Execute local processing or MEC offloading.
7. Calculate energy consumption and processing delay.
8. Calculate the reward based on the system performance.
9. Update the reinforcement learning agent using experience replay.
10. Evaluate and compare all three algorithms.

---

## 🧠 Algorithms Used

| Algorithm | Description |
|---|---|
| DDPG | Baseline deep reinforcement learning algorithm for continuous control. |
| TD3 | Improved actor-critic algorithm using twin critics and delayed policy updates. |
| Fuzzy-TD3 | TD3 integrated with fuzzy decision guidance for energy-aware control. |

The main research contribution is the problem-specific adaptation and evaluation of fuzzy-guided TD3 for energy-aware IoT-MEC task offloading.

---

## 🛠️ Technologies and Tools

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development and execution environment |
| PyTorch | Deep reinforcement learning implementation |
| NumPy | Numerical computations |
| Pandas | Data processing and analysis |
| Matplotlib | Graph generation and visualization |
| scikit-fuzzy | Fuzzy logic implementation |
| Kaggle Dataset | IoT traffic pattern data |

### Dataset

**Dataset:** IoT Traffic Generation Patterns

**Source:** Kaggle

Dataset link: https://www.kaggle.com/datasets

The project uses the IoT traffic generation patterns dataset as a reference for task workload modelling.

The reported prototype also creates a synthetic backup workload of 5,000 tasks when MATLAB device extraction returns no devices.

---

## 📊 Experimental Results

The implemented framework was evaluated using three workload scenarios:

- Low workload
- Medium workload
- High workload

The algorithms were compared based on training reward, energy consumption, processing delay, and task completion performance.

### Medium Workload Comparison

| Performance Metric | DDPG | TD3 | Fuzzy-TD3 |
|---|---:|---:|---:|
| Average Energy | 0.01708 | 0.01695 | 0.08295 |
| Average Delay | 0.12927 | 0.13198 | 0.20572 |
| Average Reward | 136.75 | 136.68 | 100.49 |
| Task Completion | 1.1899 | 1.1899 | 1.1899 |
| Training Stability | Stable | Stable | Moderate |

*Values are reported from the current experimental evaluation. Energy and delay are expressed in simulation-specific units.*

### Graphical Analysis

The following performance graphs are generated for experimental evaluation:

1. Training Reward vs Episodes
2. Average Energy Consumption Comparison
3. Average Processing Delay Comparison
4. Task Completion Comparison
5. Average Reward Comparison

### Key Observations

- DDPG and TD3 achieve higher training rewards than the current Fuzzy-TD3 configuration.
- TD3 reports slightly lower average energy consumption than DDPG in the medium workload scenario.
- Fuzzy-TD3 currently shows higher energy consumption and processing delay.
- The reported task completion metric is identical across all three algorithms and requires further validation.
- The fuzzy-guidance mechanism requires additional tuning and evaluation.

**Note:** The current experimental results do not establish Fuzzy-TD3 as superior to DDPG or TD3. Further optimization and validation are required before making an energy-efficiency improvement claim.

---

## 📁 Project Workflow

```text
IoT-MEC Energy Optimization
          |
          v
   Task Generation
          |
          v
  IoT-MEC Environment
          |
          v
    State Observation
   (Energy, Queue, Channel)
          |
          v
 Reinforcement Learning
          |
    +-----+------+
    |            |
   DDPG         TD3
                 |
          Fuzzy Guidance
                 |
             Fuzzy-TD3
                 |
                 v
      Resource Allocation
                 |
                 v
       Local / MEC Execution
                 |
                 v
       Energy and Delay
                 |
                 v
      Performance Evaluation
```

---

## 🚀 Installation and Execution

This project is developed using Google Colab.

### Step 1: Clone the repository

```bash
git clone https://github.com/harimutyala/Energy_Optimization_of_IOT_Devices_using_FUZZY_TD3.git
```

### Step 2: Open Google Colab

Visit:

https://colab.research.google.com/

### Step 3: Open the project notebook

Upload the `.ipynb` notebook or open it directly from GitHub using Google Colab.

### Step 4: Install the required libraries

```python
!pip install numpy pandas matplotlib torch scikit-fuzzy scipy
```

### Step 5: Execute the notebook

Run the notebook cells sequentially to initialize the environment, execute the algorithms, train the agents, and generate performance graphs.

*Note: Install any additional dependencies specified in the notebook.*

---

## 🔬 Testing and Evaluation

The framework includes the following testing areas:

- IoT task generation validation
- Local computation testing
- MEC offloading testing
- Resource allocation constraint validation
- Energy calculation validation
- Processing delay calculation validation
- Fuzzy inference testing
- Reinforcement learning training evaluation
- Comparative algorithm testing

---

## 🔮 Future Enhancements

The following improvements are identified for further development:

- Improve task completion calculation and validation.
- Validate simulation equations against the selected baseline research paper.
- Tune fuzzy membership functions and fuzzy decision rules.
- Optimize Fuzzy-TD3 action weighting.
- Increase training episodes.
- Perform multiple random-seed experiments.
- Conduct statistical comparisons of algorithm performance.
- Improve the energy-delay trade-off under different workloads.
- Investigate the scalability of the proposed framework.

---

## 👨‍💻 Project Team

**Project Title:** Energy-Efficient Task Offloading and Resource Allocation in IoT-MEC Networks Using a Fuzzy-Guided TD3 Framework

**Project Contributors:**

- MUTYALA HARI
- MADDULA REVANTH SRI
- MAJETY CHARAN SAI SUJITH

---

## 📌 Conclusion

This project develops a simulation-based framework for energy-efficient task offloading and resource allocation in IoT-MEC networks.

The implementation integrates DDPG, TD3, and Fuzzy-TD3 approaches to investigate reinforcement learning-based resource management under varying workload conditions.

The experimental results provide a comparative understanding of energy consumption, processing delay, and reward performance.

Although the current Fuzzy-TD3 configuration has not outperformed the baseline algorithms, the framework provides a foundation for further research, optimization, and validation of fuzzy-guided reinforcement learning for IoT-MEC networks.

---

## 📚 References

1. Fujimoto, S., van Hoof, H., and Meger, D. (2018). Addressing Function Approximation Error in Actor-Critic Methods. *International Conference on Machine Learning (ICML).*

2. Ke et al. (2019). Joint Optimization of Data Offloading and Resource Allocation in IoT-MEC Networks. *(Refer to the exact paper details in the project's literature review.)*

3. Research literature on Mobile Edge Computing, IoT task offloading, fuzzy decision-making, and energy-efficient resource allocation.

---

**Repository:** [Energy Optimization of IoT Devices using Fuzzy TD3](https://github.com/harimutyala/Energy_Optimization_of_IOT_Devices_using_FUZZY_TD3)

**Development Environment:** Google Colab

**Programming Language:** Python

**Project Domain:** Internet of Things, Mobile Edge Computing, Deep Reinforcement Learning, and Fuzzy Logic.
