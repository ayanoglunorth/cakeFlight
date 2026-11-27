# cakeFlight

A Telegram bot that compares flights across several airports and several dates in one request. Give it two departure airports, three arrival airports and a few dates, and it checks every combination and sends back the options side by side.

Flight search sites make you repeat the same query for each airport pair and each date. cakeFlight does that loop for you, from a chat.

## How a search works

1. Send `/start`.
2. Enter departure and arrival airports as comma-separated IATA codes, for example `IST, SAW` and `BER, MUC`.
3. Enter outbound and return dates as `YYYY-MM-DD`.
4. The bot builds every departure, arrival and date combination, queries them one at a time and reports progress as it goes.
5. Results come back as a formatted list.

`/cancel` stops a search at any point. Airport codes and dates are validated at each step, before any request is made.

## Run it

You need Python 3.10 or newer and a bot token from [@BotFather](https://t.me/BotFather).

```bash
git clone https://github.com/ayanoglunorth/cakeFlight.git
cd cakeFlight
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
export BOT_TOKEN=your_token      # Windows: $env:BOT_TOKEN = "your_token"
python -m bot
```

`BOT_TOKEN` can also live in a local `.env` file, which is git-ignored.

## Layout

```text
bot/
  __main__.py     entry point
  handlers.py     conversation flow (aiogram)
  search.py       builds combinations and runs the lookups
  validators.py   input parsing
  formatting.py   result messages
```

## Limits

- Lookups run one at a time with a short delay between them. This keeps the bot polite to the source, and it means a search with many combinations takes a while.
- Results come from [fast-flights](https://github.com/AWeirdDev/flights), which reads Google Flights pages. If Google changes its markup, the lookup can break until that library catches up.
- It shows prices and itineraries only. It does not book anything.
- The bot's chat messages are in Turkish.

cakeFlight is an independent project and has no affiliation with Google.

## License

[MIT](LICENSE)
