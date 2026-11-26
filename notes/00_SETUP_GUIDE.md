# Setup guide

Same setup as my first project (see `hotel-overbooking/notes/00_SETUP_GUIDE.md` for every command explained).

```bash
git clone https://github.com/abd2467/ev-smart-charging.git
cd ev-smart-charging
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Daily routine:
```bash
cd ~/ev-smart-charging
source .venv/bin/activate
git pull
```

API token (do this on day one; registration may take time):
1. Register at https://ev.caltech.edu/dataset and get a token.
2. Create a file named `.env` in the project folder containing `ACN_TOKEN=your-token-here`.
3. `.env` is gitignored, so the token never reaches GitHub.

