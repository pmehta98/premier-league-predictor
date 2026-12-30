# Premier League Match Predictor 2026-27

Pick any Premier League match still to be played this season and get the chance of a home win, a draw or an away win.

![Example prediction: Man United v Sunderland](man-united-v-sunderland-card.png)

## Run it

**In Google Colab (nothing to install):** [open the notebook in Colab](https://colab.research.google.com/github/pmehta98/premier-league-predictor/blob/main/premier-league-predictor.ipynb) and choose **Runtime > Run all**.

**On your computer:**

```
pip install jupyter pandas scikit-learn scipy
jupyter notebook premier-league-predictor.ipynb
```

Then type a home team and an away team in the box at the bottom. If the match has already been played, you'll be asked to enter another.

## How it works

1. It reads Premier League and Championship results since August 2023. Recent matches count more.
2. It learns how good each team is at scoring and defending, using a Poisson regression.
3. It estimates each team's goals in the new match.
4. It adds up the chance of every score to get the three percentages.

The match data is saved inside the notebook. When you run it, it also tries to get newer Premier League results from football-data.co.uk.

## How accurate is it?

On 933 past matches (August 2024 to December 2026), using only results from before each match, it picked the right result 49% of the time. Always picking the home team got 42%.

It doesn't know about injuries, transfers, line-ups or new managers. It is for learning and fun, not betting.

## Credits

- Data: [openfootball](https://github.com/openfootball/football.json), the [Fantasy Premier League archive](https://github.com/vaastav/Fantasy-Premier-League) and [football-data.co.uk](https://www.football-data.co.uk)
- Inspired by *Can a model predict a Premier League result?* (AI Product House, Mariana Antaya)

Not affiliated with the Premier League or any club.
