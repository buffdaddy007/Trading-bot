# MT5 Pro Trader v3.0

Core foundation for a professional MT5 trading bot.

## Setup

1. Create a virtual environment
2. Install dependencies: `pip install -r requirements.txt`
3. Edit `.env` with your MT5 credentials
4. Run `python main.py`

## Project Structure

- `config/`: settings and symbol lists
- `core/`: MT5 connection, scanning, logging, database, account, scheduler
- `strategies/`: trading logic
- `execution/`: order and position execution
- `risk/`: risk sizing and stop management
- `dashboard/`: reporting and status
- `telegram/`: alerts
- `data/`: persistent database
- `tests/`: unit tests
