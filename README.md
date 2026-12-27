# rps-bot

A Rock Paper Scissors web app where the bot learns your habits to predict your next move.

**[Play it here](https://brendanttang.github.io/rps-bot/)**

<p align="center">
  <img src="screenshots/ss-light.png" width="49%" alt="The game in light mode, with the score, both moves and the three buttons" />
  <img src="screenshots/ss-dark.png" width="49%" alt="The game in dark mode" />
</p>

## Features

- **Learning bot:** predicts your next move from the moves you have already played.

## How it works

The bot is a first-order Markov chain, which means that it predicts your next move using only your last one. Each round:

1. **Predict:** look up which move you have played most often after your last move. Ties are broken at random.
2. **Counter:** play the move that beats the prediction. If there is nothing to go on yet, play at random.
3. **Learn:** add your actual move to the counts. This happens after the bot has chosen, so it never sees your move early.

## Getting Started

```bash
git clone https://github.com/brendanttang/rps-bot
cd rps-bot
```

Open `index.html` in a browser to play. There is nothing to install.

## Testing

`port.py` is a Python version of the bot that replays recorded games and checks how often it guesses the next move. It needs Python 3.6 or newer and no other packages.

```bash
python3 port.py games.txt
```

Put one game on each line of `games.txt`, listing only the player's moves:

```text
rock, paper, scissors, rock
r p s r
rpsr
```

It prints the accuracy and saves every prediction to `predictions.csv`.

## Results

The bot guessed 40.8% of moves correctly, compared with 33.3% by chance. The test replays 25,000 moves by 500 people (50 each), and the bot made a prediction for 23,005 of them. It skips a move when it has nothing to go on yet.

The [dataset](https://github.com/kuro-lab/RPSdata) comes from the paper [Human Randomness in the Rock-Paper-Scissors Game](https://www.mdpi.com/2076-3417/12/23/12192) (2022). To reproduce the result, run this from the `rps-bot` folder:

```bash
git clone https://github.com/kuro-lab/RPSdata /tmp/RPSdata
for i in {1..500}; do cat /tmp/RPSdata/Human_and_computer_hand_series_data/Human_hand_data/$i.csv; echo; done > /tmp/games.txt
python3 port.py /tmp/games.txt /tmp/predictions.csv
```

```text
500 games, 25000 moves, wrote /tmp/predictions.csv
accuracy 9382/23005 = 40.8% (random play would be 33.3%)
```

You will likely play differently online than in person, so your own results may vary. 

## Project structure

```text
rps-bot/
├── screenshots/
├── .gitignore
├── index.html      # Page layout
├── port.py         # Python version for testing accuracy
├── README.md
├── script.js       # Game and bot
└── styles.css      # Light and dark themes
```
