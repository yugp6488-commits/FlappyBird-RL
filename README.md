# Flappy Bird Deep Q-Network (DQN)

This project implements a Reinforcement Learning agent that learns to play Flappy Bird from scratch using a Deep Q-Network (DQN). The agent utilizes PyTorch and the `flappy-bird-gymnasium` environment.

## Architecture

The project solves the standard Q-Learning instability issues using two key techniques:
*   **Experience Replay (`experience_replay.py`):** Stores past game transitions (state, action, reward, next state) in a queue. The agent samples random batches from this memory to break the correlation between sequential frames.
*   **Target Network (`dqn.py`):** Uses a dual-network setup (a Policy Network and a Target Network). The Target Network's weights are frozen and only sync with the Policy Network periodically to prevent the "moving target" problem during training.

## Project Structure

*   `agent.py`: The main training loop, environment interaction, and optimization logic.
*   `dqn.py`: The PyTorch neural network architecture (Multi-Layer Perceptron).
*   `experience_replay.py`: The memory buffer data structure using `collections.deque`.
*   `parameters.yaml`: The configuration file containing all hyperparameters (learning rate, epsilon decay, batch size, etc.).


Ensure you have Python installed, then install the required dependencies:

```bash
pip install torch gymnasium flappy-bird-gymnasium pyyaml
