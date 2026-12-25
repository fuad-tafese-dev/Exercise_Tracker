# Exercise Tracker

This is a Python script that logs my workouts to a Google Sheet. I type what exercise I did, and it works out the duration and calories using the Nutritionix API, then adds a row with the date, time, exercise, duration, and calories through the Sheety API.

It was good practice chaining two APIs together — the output of the first becomes the input of the second. I also learned to keep API keys in environment variables instead of writing them in the code.

## How to run it

You need Python, a Nutritionix account, and a Sheety project connected to a Google Sheet:

```
pip install requests
python main.py
```

Set these environment variables first: `NUTRITIONIX_APP_ID`, `NUTRITIONIX_API_KEY`, `SHEETY_USERNAME`, `SHEETY_PROJECT`, `SHEETY_SHEET`, and `SHEETY_AUTH`. The script also uses my age, weight, and height to estimate calories, so adjust those values for yourself.

Fuad Tafese — github.com/fuad-tafese-dev
