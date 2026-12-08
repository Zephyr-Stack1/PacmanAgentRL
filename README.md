# Pac-Man: Q-Learning

## Project Overview

Our project uses a Pac-Man agent to implement a Q-Learning-based reinforcement learning algorithm. The agent continuously observes states and selects actions while it interacts with the game environment. It also calculates rewards and updates its Q-table, gradually improving its strategy.

Main features:

* Autonomous learning based on Q-Learning.  
* Epsilon-greedy action selection to balance exploration and exploitation.  
* A reward mechanism that encourages the agent to collect food, avoid danger, and win games.  
* Saving and loading training data to support incremental training.  
* Automatic switching between training and evaluation modes.  
* Recording, analyzing, and visualizing training results.

## Project Files

### Original Game Framework

| File | Description |
| :---- | :---- |
| `pacman.py` | The main Pac-Man game program |
| `game.py` | The game environment and basic interfaces |
| ... |

### Custom Implementation

| File | Description |
| :---- | :---- |
| `myAgents.py` | The Q-Learning agent implementation |
| `analyze_training_history.py` | The training results analysis and visualization |
| `README.md` | The project documentation |

### Generated Files

| File | Description |
| :---- | :---- |
| `q_learning_training_v2.pkl` | It stores the Q-table and training information |
| `q_learning_training_history_v2.csv` | It stores training and evaluation history |
| `training_score_distribution.png` | The generated training score curve |

### Requirements and Installation

Our project is developed using Python 3\. The Q-Learning algorithm is implemented primarily using Python standard libraries and requires no additional machine learning frameworks.

Install Matplotlib for data visualization:

```sh
pip install matplotlib
```

## How to Run

### Start the Game

```sh
python pacman.py -p TimidAgent
```

### Train the Agent

```sh
python pacman.py -p TimidAgent -n 1000 -q
```

&nbsp;

| Argument | Description |
| :---- | :---- |
| `-p` | This specifies the agent |
| `-n` | This specifies the number of games |
| `-q` | This disables the graphical interface |
| `-l` | This specifies the game layout |

### Resume Training

When the program starts, it automatically checks for and loads the saved PKL file. If the PKL file does not exist, it automatically initializes a new Q-table.

By default, the agent saves training data every 50 training episodes and then automatically switches to evaluation mode when reaching its training episode limit.

## Algorithm Design

### Q-Learning

The Q-Learning algorithm updates the Q-value that is associated with a state-action pair using the following formula:

Q(s,a) \<- Q(s,a) \+ alpha \[r \+ gamma \* max Q(s',a') \- Q(s,a)\]

The agent uses an epsilon-greedy strategy to select its actions and as training progresses, the probability of random exploration gradually reduces.

### State Space

The following features are used to represent the game state to reduce the complexity of the state space:

* Currently legal actions.  
* Relative direction and distance category of the nearest dangerous ghost.  
* Relative direction and distance category of the nearest scared ghost.  
* Relative direction and distance category of the nearest food pellet.

Manhattan distance is used and calculated, then divided into four discrete categories.

### Reward Function

| Behavior | Reward |
| :---- | ----: |
| Agent takes one step | \-1 |
| Agent eats a food pellet | \+100 |
| Agent eats a power capsule | \+250 |
| Agent wins the game | \+2000 |
| Agent loses the game | \-2000 |
| Agent moves closer to a dangerous ghost within the danger range | \-20 |
| Agent moves away from a dangerous ghost from within the danger range | \+10 |
| Agent is adjacent to a dangerous ghost without losing | \-100 |
| Agent moves toward the nearest food without eating food | \+4 |
| Agent moves away from the nearest food without eating food | \-2 |
| Agent moves closer to a scared ghost | \+5 |

### Training Parameters

| Parameter | Default Value | Description |
| :---- | ----: | :---- |
| Alpha | 0.2 | The learning rate |
| Gamma | 0.9 | The discount factor |
| Epsilon | 0.3 | The initial exploration probability |
| Epsilon Decay | 0.995 | The exploration probability decay factor |
| Minimum Epsilon | 0.02 | The minimum exploration probability |
| Save Interval | 50 | The training data saving interval |
| Training Number | 1000 | The maximum number of training episodes per run |

### Key Functions

myAgents.py

| Function | Description |
| :---- | :---- |
| `get_state_key()` | It extracts game state features |
| `get_candidate_actions()` | It retrieves candidate legal actions |
| `choose_action()` | It selects an action using the epsilon-greedy strategy |
| `calculate_reward()` | It calculates rewards based on state transitions |
| `update_q_learning()` | It updates Q-values in the Q-table |
| `getAction()` | It performs the agent's decision-making process |
| `final()` | It handles game termination and training status |
| `load_training_data()` | It loads previously saved training data |
| `save_training_data()` | It saves training data |
| `recordEpisode()` | It records the results of each game |

analyze\_training\_history.py

| Function | Description |
| :---- | :---- |
| `load_training_history()` | It loads training history data |
| `get_parameter_legend()` | It generates a legend for training parameters |
| `draw_score_distribution()` | It analyzes scores and generates the training curve |
| `main()` | It parses command-line arguments and runs the analysis |

## Results and Analysis

### Generate Training Results

```sh
python analyze_training_history.py
```

Alternatively, specify the input and output files:

```sh
python analyze_training_history.py q_learning_training_history_v2.csv --output training_score_distribution.png
```

The program reads the training records from the CSV file. It excludes evaluation records and processes valid records with cumulative training episode numbers no greater than 2,000. It calculates the average score for every group of 10 records to generate the training score curve.

### Evaluation Metrics

| Metric | Description |
| :---- | :---- |
| Score | The cumulative custom reward for each game |
| Win Rate | The percentage of games won |
| Steps | The number of actions taken in each game |
| Q-value Count | The number of state-action pairs stored in the Q-table |
| Epsilon | The current exploration probability |

Any changes in the average score reflect the agent's learning performance during training. The win rate, number of steps, and score stability can also evaluate its performance.

Note that `Score` represents the cumulative reward calculated by the custom reward function, not the original Pac-Man game score.

## External Libraries and APIs

| Library or Framework | Purpose |
| :---- | :---- |
| `random` | The random action selection |
| `pickle` | The training data serialization |
| `csv` | The reading and writing of training records |
| `collections` | The Q-table data structure |
| `datetime` | The timestamp recording |
| `argparse` | The command-line argument parsing |
| `matplotlib` | The data visualization |
| Pac-Man Framework | The game environment and agent interfaces |

## Github Link
| https://github.com/Zephyr-Stack1/PacmanAgentRL |

&nbsp;
