# AutoBuy — how to use it

AutoBuy snipes items off the FT auction for you: you describe once what you want and what you'll pay, and the client flips through the auction, finds a matching listing and takes it.

It runs on **a single client**. The second client and the "Buyer" and "Checker" modes are no longer needed: version 26.3 doesn't have them.

![The Auto Buy tab](../.gitbook/assets/autobuy-01-tab.png)

---

## Before you start

- Nursultan client 26.3 and an FT account, in a world on an anarchy server.
- Money on that account. Listings above your balance are skipped.

---

## Step 1. Build your shopping list

Open the client menu and go to the **"Auto Buy"** tab. Items are grouped into categories: armor, arrows, blocks, consumables, potions, spheres, talismans, tools, other.

The switch on the right of a row adds the item to the list. Disabled items are ignored entirely.

![An item row](../.gitbook/assets/autobuy-02-item-row.png)

---

## Step 2. Configure each item

Click the **three dots** on the right of a row (or **right-click** the row) to open its settings.

![Item settings](../.gitbook/assets/autobuy-03-item-settings.png)

| Setting | What it does |
| --- | --- |
| **Max Price for Item** | Your price ceiling. Counted **per unit**: a stack of 16 for 32,000 is 2,000 apiece. While this is `0`, the item is never bought |
| **Include in Auto Parser** | Lets the auto-parser overwrite this item's price. On by default |
| **Min Count** | Stackable items only. Listings below that count are skipped |
| **Min Durability Percentage** | Damageable items only. Filters out worn-out armor and tools. 50 % by default |
| **Ignore Thorns** | Armor only. Skips pieces enchanted with Thorns. On by default |

You can type prices by hand, but the auto-parser is faster.

---

## Step 3. Fill in prices with the auto-parser

The auto-parser walks the auction on its own, checks what the item currently sells for, and writes the result into "Max Price for Item".

It is a separate module now: **Misc → Auto Parser**.

| Setting | What it does |
| --- | --- |
| **Decrease Prices** | How many percent to cut off the market price. 0 to 90 %, 40 % by default |

**How the price is calculated.** The parser runs `/ah search <item>`, collects the prices of every matching listing on the page, converts them to per-unit prices, takes the median, subtracts the "Decrease Prices" percentage and rounds to thousands.

**How to run it:**

1. Join a world on an anarchy server.
2. Enable the **Auto Parser** module and leave the game alone until it finishes.

The parser only visits items that are **enabled** and have **"Include in Auto Parser"** ticked. For every item it prices it logs a line with the name and the new price, finishes with "Auto Parser successfully completed work", and the module turns itself off.

![The auto-parser in chat](../.gitbook/assets/autobuy-05-autoparser-chat.png)

The parser understands the server's replies: if an item isn't listed it moves on; if the server asks it to wait after joining or complains about AFK, it comes back to the item later.

---

## Step 4. Start AutoBuy

1. Join a world on an anarchy server.
2. Enable the **Misc → Auto Buy** module.
3. Open the auction: `/ah`, or `/ah search <whatever you're after>`.

Order matters: the module first, the command second. AutoBuy remembers the command and later reopens the auction with the same search.

From here the client refreshes the page, reads the listings and buys on its own. Your job is to leave the menu open.

| Module setting | What it does |
| --- | --- |
| **Refresh Delay** | Pause before refreshing the page. 0 to 5000 ms, 750 ms by default |
| **Buy Delay** | Pause before buying a match. 0 to 5000 ms, 750 ms by default |

The client adds up to one random second to each pause.

While the module is on and any menu is open, **walking, jumping and sprinting are blocked**. That's intended, not a bug.

---

## What happens on its own

- **Buying.** The client takes a matching listing if its per-unit price is within yours and your balance covers it, then scans the page again.
- **Server hopping.** Roughly every 10 minutes the client moves to the next anarchy server (`/an…`), waits about 15 seconds and opens the auction with your last search.
- **The auction hangs.** If the menu doesn't respond within 5 seconds, the client opens the auction again.

---

## How to stop

Disable the **Auto Buy** module. If you only close the auction, buying pauses, but the client opens it again at the next server hop.

---

## If something doesn't work

### "Port for AutoBuy not found…"

That message comes from the old version, which needed two clients. Close the game and start 26.3 from the launcher.

### The module is on but nothing happens

It waits for you to open the auction with a command. If `/ah` was already open when you enabled the module, close it and type the command again.

### The module won't turn on

Auto Buy and Auto Parser only turn on inside a world: join a server first.

### Nothing gets bought even though listings exist

Usually the price: "Max Price for Item" is still zero, or below market. Also check that the item's switch is on and that you can afford the whole listing, not just one unit. "Min Count" or "Min Durability Percentage" may also have filtered the listing out.

### The auto-parser turned off early

It turns off when you change worlds or servers. Enable it again.

### The auto-parser skipped an item

That means nothing is listed right now, or no listing matched. The old price is left alone — the parser never writes a zero.

---

## In short

1. Enable the items you want on the "Auto Buy" tab.
2. Join an anarchy server and enable Auto Parser to fill in prices.
3. Enable Auto Buy and open `/ah`.
4. Leave the auction open.
