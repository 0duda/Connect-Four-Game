# Connect Four Game, Adversarial Search and Decision Trees
This project is an implementation of the classic Connect Four game,  extended with AI opponents based on Monte Carlo Tree Search (MCTS) and Decision Trees (DT). It was developed for the Artificial Intelligence course (BSc in Artificial Intelligence and Data Science, University of Porto, 2024/2025).

# Authors
* Carolina Proença
* Eduarda Neves
* Maria Morais

# Project Structure
- Assignment.pdf - assignment
- connect4.py - game engine, board construction, win checking and player handling
- iris.csv - dataset used for testing decision tree functionality
- mcts_dataset_easy.csv, mcts_dataset_medium.csv, mcts_dataset_hard.csv - generated datasets for the three difficulty levels of Monte Carlo Tree Search
- decision_tree_model.py - builds and trains a Decision Tree 
- mcts.py - implementation of the MCTS algorithm
- play.py - initiates the game from the terminal
- work.ipynb - jupyter notebook used for submission with explanations and organized results

# Dependencies
* Python 3.11
* Librarys: 
 * pandas
 * numpy
 * matplotlib

# How to run 
To run the game you need to enter the project diretory and run:

```bash
python3 play.py

