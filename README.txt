WINDOWS TELEGRAM PHONE NUMBER CHECK BOT
======================================

1. Install Python 3.11 or 3.12 from https://www.python.org/downloads/windows/
   Select Add Python to PATH in the installer if offered.
2. Extract the ZIP into a normal folder (do not run files inside the ZIP).
3. Open Telegram, find @BotFather, send /newbot, and follow its prompts.
   Copy the token privately. Do not send it to anyone or put it in bot.py.
4. Double-click setup.bat to create a local virtual environment and install dependencies.
5. Double-click run.bat. Paste your token at the hidden prompt and press Enter.
   The token is not saved by the script. You will be prompted on every launch
   unless you configure the TELEGRAM_BOT_TOKEN environment variable yourself.
6. Open your new bot in Telegram and send /start. Send /num followed by a
   number you are authorized to check, or simply send that number.
7. Keep the command window open and the PC awake and online. Ctrl+C stops the bot.

If batch files are blocked, run these in Command Prompt from the extracted folder:
    py -3 -m venv .venv
    .venv\Scripts\python.exe -m pip install -r requirements.txt
    .venv\Scripts\python.exe bot.py
Use python instead of py -3 if the Python launcher is not installed.

FEATURES AND LIMITATIONS
- Indian local-format numbers are the default. Other countries: use +country code.
- Numbering-plan validity, country, region, number type, numbering area and
  original carrier metadata where available. No live subscriber or SIM lookup.
- Original carrier may not be the current carrier after number portability.
- Area is numbering metadata, not a person's address, GPS or live location.
- Validity does not prove the number is assigned, active or reachable.
- Private Telegram chats only; no third-party number lookup API or local history.
  Telegram itself handles messages, and chats may persist on Telegram.
- If you want to restrict access to yourself, keep the bot username private
  (this alone is not access control); this version accepts private chats from
  anyone who finds the bot, and only returns non-identifying numbering metadata.
- If a token is leaked, revoke it using BotFather and generate a new one.
- If another bot process is polling using the same token, stop it first.

Verification: Python syntax was checked during packaging. Live Telegram polling
and dependency installation were not tested in the packaging environment.
