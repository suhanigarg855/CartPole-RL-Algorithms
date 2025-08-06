# Reinforcement Learning on CartPole-v1 🚀

This project implements and compares three foundational Reinforcement Learning (RL) algorithms on the classic `CartPole-v1` environment using **PyTorch** and **OpenAI Gym**.

It was developed both as:
- ✅ A course assignment submission
- ✅ A personal project demonstrating RL skills on GitHub

---

## 📚 Algorithms Implemented

### 1. Deep Q-Network (DQN)
- Value-based method using a neural network to estimate Q-values
- Key components:
  - Experience Replay Buffer
  - Target Network
  - ε-greedy Exploration

### 2. REINFORCE (Policy Gradient)
- Monte Carlo policy gradient method
- Learns a stochastic policy via softmax outputs
- Normalized returns for variance reduction

### 3. Actor-Critic (A2C)
- Hybrid approach combining value and policy learning
- Separate Actor and Critic networks
- Advantage calculated using TD(0) estimation

---

## 🗂️ Project Structure

```
Assignment1_RL/

├── code_notebooks/                     # Implementation notebooks
│   ├── dqn_cartpole.py
│   ├── reinforce(policygradient).py
│   └── actor_critic.py
|
├── Trained_models/                        # Trained model weights
│   ├── dqn_cartpole.pt
│   ├── reinforce_cartpole.pt
│   ├── actor_cartpole.pt
│   └── critic_cartpole.pt
│
├── report/                        # Analysis and answers
│   └── RL_Analysis_Report.pdf
│
├── README.md                      # Project overview (this file)
└── requirements.txt               # Dependencies
```

---

## 🔧 Setup Instructions

### ✅ Install Dependencies

```bash
pip install -r requirements.txt
```

Or manually install:

```bash
pip install torch gym matplotlib numpy
```

---

## ▶️ How to Run

Each notebook is self-contained. You can run them in:

- **Google Colab** (recommended)
- **Jupyter Notebook / VS Code**

### Training Scripts

- `code_notebooks/dqn_cartpole.py`
- `code_notebooks/reinforce(policygradient).py`
- `code_notebooks/actor_critic.py`

Each script:
- Trains for 1000 episodes
- Saves the trained model(s) to `Trained_models/`
- Optionally plots reward graphs

---

## 📊 Results Summary

| Algorithm     | Final Avg Reward | Convergence | Stability |
|---------------|------------------|-------------|-----------|
| DQN           | ~350             | ~250 eps    | High      |
| REINFORCE     | ~450             | ~500 eps    | Medium    |
| Actor-Critic  | ~0               | Did not     | Low       |

Full metrics and explanation are in the [report](report/RL_Analysis_Report.pdf).

---

## 🧠 Key Learnings

- Deepened understanding of policy and value-based RL
- Importance of stability (e.g., replay buffer, TD learning)
- How advantage estimation and variance affect learning

---

## 👩‍💻 Author

**Suhani Garg**  
📅 06 August 2025  
🔗 [LinkedIn](https://www.linkedin.com/in/suhani-garg-1441a6228/) 
🌐 [GitHub](https://github.com/suhanigarg855)

---

## 📝 License

This project is provided for educational and demonstration purposes. Feel free to use, fork, or modify with credit.

