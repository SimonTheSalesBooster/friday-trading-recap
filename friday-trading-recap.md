# edge-friday-recap

Friday trading reflection. Reviews the week's actual trades against the Edge discipline rules and the Toni Research Lab checklist. Walks through 6 sections interactively, then saves the completed recap to Notion under The Compounding Firm.

---

## Step 1 — Pull this week's trade data

Source: Income Portfolio sheet `1Ff-viDezKu-3K33sZnF6WDrjW-gRzAfsJFEzw9Hrfkg`

```python
import subprocess, json, os, sys
from datetime import datetime, timedelta

# Load credentials
env = {}
with open(os.path.expanduser("~/.claude/.env")) as f:
    for line in f:
        line = line.strip()
        if "=" in line and not line.startswith("#"):
            k, v = line.split("=", 1)
            env[k.strip()] = v.strip().strip('"')

CLIENT_ID = env.get("GOOGLE_CLIENT_ID_FULL")
CLIENT_SECRET = env.get("GOOGLE_CLIENT_SECRET_FULL")
REFRESH_TOKEN = env.get("GOOGLE_REFRESH_TOKEN_FULL")
SHEET_ID = "1Ff-viDezKu-3K33sZnF6WDrjW-gRzAfsJFEzw9Hrfkg"

# Refresh token
r = subprocess.run([
    "curl", "-s", "-X", "POST", "https://oauth2.googleapis.com/token",
    "-d", f"client_id={CLIENT_ID}&client_secret={CLIENT_SECRET}&refresh_token={REFRESH_TOKEN}&grant_type=refresh_token"
], capture_output=True, text=True)
token = json.loads(r.stdout)["access_token"]

def fetch_range(tab, cell_range):
    import urllib.parse
    tab_enc = urllib.parse.quote(tab)
    url = f"https://sheets.googleapis.com/v4/spreadsheets/{SHEET_ID}/values/{tab_enc}!{cell_range}"
    r = subprocess.run(["curl", "-s", "-H", f"Authorization: Bearer {token}", url], capture_output=True, text=True)
    return json.loads(r.stdout).get("values", [])

# Current week bounds (Mon-Fri)
today = datetime.now()
monday = today - timedelta(days=today.weekday())
week_start = monday.strftime("%-m/%-d/%Y")

# Pull CSP data (cols A-N, rows 2-300)
csp_rows = fetch_range("1️⃣ CSP", "A2:N300")

# Pull Spreads data (cols A-P, rows 2-300)
spread_rows = fetch_range("2️⃣ Credit Spreads", "A2:P300")

# Parse week's activity
new_csps = []
closed_spreads = []
open_spreads_past_21 = []
winners_at_50pct = 0
total_closed_winners = 0

for row in csp_rows:
    if len(row) < 2 or not row[1]:
        continue
    open_date = row[1]
    # Check if opened this week
    try:
        od = datetime.strptime(open_date, "%m/%d/%Y")
        if od >= monday:
            new_csps.append(row)
    except:
        pass

for row in spread_rows:
    if len(row) < 2 or not row[0]:
        continue
    entry_date = row[0]
    status = row[15] if len(row) > 15 else ""
    close_date = row[11] if len(row) > 11 else ""
    days_held = row[8] if len(row) > 8 else ""
    profit = row[12] if len(row) > 12 else ""
    entry_price = row[5] if len(row) > 5 else ""
    exit_price = row[6] if len(row) > 6 else ""
    symbol = row[2] if len(row) > 2 else ""
    contracts = row[10] if len(row) > 10 else ""
    
    # Closed this week
    if status == "Closed" and close_date:
        try:
            cd = datetime.strptime(close_date, "%m/%d/%Y")
            if cd >= monday:
                closed_spreads.append(row)
                # Check 50% harvest
                try:
                    ep = float(entry_price)
                    xp = float(exit_price)
                    # If exit >= 50% of entry (credit), that's a 50% harvest
                    if ep > 0 and (ep - xp) / ep >= 0.45:  # ~50% within rounding
                        winners_at_50pct += 1
                    if float(profit.replace("$","").replace(",","")) > 0:
                        total_closed_winners += 1
                except:
                    pass
        except:
            pass
    
    # Open positions past Day 21
    if status != "Closed":
        try:
            dh = int(days_held) if days_held else 0
            if dh > 21:
                open_spreads_past_21.append(f"{symbol} ({dh} days)")
        except:
            pass

# Summary stats
week_pnl = sum(float(r[12].replace("$","").replace(",","")) for r in closed_spreads if len(r) > 12 and r[12]) if closed_spreads else 0
wins = [r for r in closed_spreads if len(r) > 12 and r[12] and float(r[12].replace("$","").replace(",","")) > 0]
losses = [r for r in closed_spreads if len(r) > 12 and r[12] and float(r[12].replace("$","").replace(",","")) < 0]

print(f"""
EDGE FRIDAY RECAP — {today.strftime('%B %d, %Y')}
Week of {monday.strftime('%b %d')}
{"="*50}

WEEK STATS
New CSPs opened:     {len(new_csps)}
Spreads closed:      {len(closed_spreads)} ({len(wins)} wins / {len(losses)} losses)
Week realized P/L:   ${week_pnl:,.0f}
50% harvest closes:  {winners_at_50pct}
Positions past D21:  {len(open_spreads_past_21)} {('-- ' + ', '.join(open_spreads_past_21)) if open_spreads_past_21 else '(clean)'}
{"="*50}
""")
```

Run the script above to load this week's data. Then conduct the 6-section review below, grounding each section in the actual numbers.

---

## Step 2 — The 6-Section Review

Work through each section with Simon. Ask one focused question per section, grounded in the week's data. Wait for his answer before moving to the next. Capture his response for the Notion save.

---

### SECTION 1 .. WHAT I DID WELL

Reference: new positions opened, any early closes at 50%, Day 21 compliance.

Prompt Simon:
> "You opened [N] new CSPs and [N] spreads this week. [If 50% harvest] You closed [N] positions at the 50% target -- that's the machine working. What else went right? Rate 1-10."

Listen, capture.

---

### SECTION 2 .. DID I FOLLOW MY PLAN?

Reference: Day 21 violations, any positions opened outside the watchlist.

Prompt Simon:
> "[If violations] [Symbols] ran past Day 21. [If clean] Day 21 was clean. Did you define the thesis before each entry, or did any trades feel improvised? Rate 1-10."

Listen, capture.

---

### SECTION 3 .. BEST DECISIONS THIS WEEK

Prompt Simon:
> "What was the single best decision you made this week -- a pass, a size, a close, staying flat? Walk me through it."

Listen, capture.

---

### SECTION 4 .. WHERE I LOST DISCIPLINE

Reference: any Day 21 violations, any watching P&L mid-session, any position sizing outside the 1% rule.

Prompt Simon:
> "[If Day 21 violations] [Symbols] were held [N] days past Day 21. That's the discipline gap. What drove that decision, and what's the lesson? Rate 1-10."

Listen, capture.

---

### SECTION 5 .. RISK MANAGEMENT CHECK

Reference: deployment %, concentration, largest single-name exposure.

Prompt Simon:
> "Daily risk limit respected? No averaging down? Was there any moment this week where emotion got ahead of process? Rate 1-10."

Listen, capture.

---

### SECTION 6 .. MONDAY IMPROVEMENTS

Prompt Simon:
> "One thing to repeat next week. One thing to stop. What's the process change before Monday opens?"

Listen, capture.

---

## Step 3 — Save to Notion

After all 6 sections, save the completed recap as a child page under The Compounding Firm.

Parent page ID: `d45b3718772c419ab9e7294a62401fa4`

Page title: `Income Portfolio Friday Recap -- [Date]`

Content format:
```
Week of [Mon date]

WEEK STATS
- New CSPs opened: [N]
- Spreads closed: [N] ([W] wins / [L] losses)  
- Week realized P/L: $[X]
- 50% harvest closes: [N]
- Day 21 violations: [N] ([symbols])

SECTION 1 -- WHAT I DID WELL
[Simon's answer] | Score: [X]/10

SECTION 2 -- DID I FOLLOW MY PLAN?
[Simon's answer] | Score: [X]/10

SECTION 3 -- BEST DECISIONS THIS WEEK
[Simon's answer]

SECTION 4 -- WHERE I LOST DISCIPLINE
[Simon's answer] | Score: [X]/10

SECTION 5 -- RISK MANAGEMENT CHECK
[Simon's answer] | Score: [X]/10

SECTION 6 -- MONDAY IMPROVEMENTS
Repeat: [X]
Stop: [Y]

"Review with honesty. Protect capital. Improve the process."
```

Use Notion MCP: `notion-create-pages` with parent_id `d45b3718772c419ab9e7294a62401fa4`.

---

## Edge Rules Reference (for grounding each section)

- Day 21 hard close .. no exceptions. No "one more day."
- 50% of max profit = close the winner. Not 60%, not 70%.
- VIX 18-21 = 50% deployment target (spreads max loss basis).
- 1% of net liq per position maximum.
- Never average down into a losing spread.
- Watchlist: META NVDA AMD GOOG PLTR AAPL AMZN MSFT ANET TSLA AVGO ORCL MA V JPM GE BA RACE LIN

---

*Runs every Friday after US market close. Cron: `14 22 * * 5` (22:14 Vienna / 16:14 ET).*
