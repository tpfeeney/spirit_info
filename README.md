# SpiritInfo

A Discord bot for the Spirited Reviews community. It looks up whiskey reference data (Rare Character and NBC codes, mashbills, brands, acronyms, distilleries and DSP numbers), shows bottle values, runs raffles and bottle splits, announces birthdays and new YouTube uploads, and keeps the server's reference topics.

- [Quick reference](#quick-reference)
- [Who sees what](#who-sees-what)
- [Lookups: /lookup and /dsp](#lookups)
- [Reference topics: /ref](#reference-topics-ref)
- [Bottle values: /value](#bottle-values-value)
- [Raffles](#raffles)
- [Bottle and sample splits](#bottle-and-sample-splits)
- [Birthdays](#birthdays)
- [Suggestions](#suggestions-suggest)
- [YouTube announcements](#youtube-announcements)
- [Owner tools and data files](#owner-tools-and-data-files)
- [Setup and running](#setup-and-running)
- [Troubleshooting](#troubleshooting)

---

## Quick reference

| Command | Who | What it does |
| --- | --- | --- |
| `/help [topic]` | Everyone | How to use the bot, with a link to the full guide at getspiritedreviews.com/spiritbot.html |
| `/lookup` | Everyone | Look up an RC or NBC code, mashbill, brand, acronym, distillery or DSP number |
| `/dsp` | Everyone | Browse distilleries by state and city |
| `/ref` | Everyone | Reference topics: batches, BTAC releases, barrel codes, mashbill guides |
| `/value`, `/value-search` | Everyone | Bottle values from BourbonValues.com |
| `/enter`, `/leave`, `/entries` | Everyone | Join, leave or check a raffle |
| `/split bottle`, `/split samples` | Everyone | Start a bottle split (fixed pieces) or sample split (pick a size) |
| `/bday set`, `remove`, `upcoming` | Everyone | Record your birthday and see upcoming ones |
| `/suggest` | Everyone | Send a correction or new info to the bot owner |
| `/ytalerts list` | Everyone | See which YouTube channels are announced |
| `/raffle …` | Raffle hosts | Open, draw, close and manage a raffle |
| `/split status`, `paid`, `remove`, `remind`, `edit`, `close`, `reopen` | Split hosts | Manage a split: totals and materials, confirm payments, free claims, remind, change limits and amounts |
| `/ref-edit`, `/ref-add`, `/ref-remove` | Manage Messages | Edit the reference topics |
| `/raffle-admin …` | Administrators | Private raffle controls: odds, quiet adds, removals and blocks |
| `/bday-admin …` | Manage Server | Birthday channel, time and member birthdays |
| `/reload-data`, `/ytalerts add/remove/check`, `/value-debug` | Bot owner | Data reloads, YouTube channels, BourbonValues troubleshooting |

**Hosts** are whoever started the raffle or split, the person who started the thread, and anyone with Manage Messages. **Bot owner** is the account in `OWNER_ID`.

You can change who can use any command under **Server Settings → Integrations → SpiritInfo**. Discord applies this per whole command (for example all of `/bday-admin`), not per option.

---

## Who sees what

- **`/lookup` and `/ref`:** only you see the answer. The channel sees a one-line note of what you looked up, so others can run it too. Add `share:True` to post the full answer for everyone.
- **`/value`:** posts for everyone unless you add `private:True`.
- **Splits:** the card and claim lines are public. Totals, payment links and "I've paid" notices go only to the member and the host, by private reply and DM.
- **"Not found" messages, pick-lists, receipts and admin replies** are always private.
- **Private replies disappear when Discord reloads.** Run the command again to see them.

---

## Lookups

### `/lookup type:<type> query:<text> [share]`

Pick the **type** first, then type your **query**. It autocompletes from that type, and capitalization doesn't matter. Without an exact match you get the closest match, a private pick-list, or "Did you mean" suggestions.

| Type | Search with | The card shows |
| --- | --- | --- |
| `rc` | The letters before the dash (`R80`) | Mashbill, source, distillery, age, proof, series, wax color, notes and sources. *Inferred* means an unconfirmed educated guess. |
| `nbc` | An NBC code | The same kind of details |
| `mashbill` | A mashbill name | The grain breakdown and every brand made from it |
| `brand` | A brand or older bottle name | Its mashbill; *Listed as* shows the parent brand |
| `acronym` | The acronym, or part of its meaning (`weller`) | What it stands for, plus a note for some (BIN, Hazmat, UV) |
| `dsp (distillery)` | A DSP number (`DSP-KY-113` or `KY-113`), a TTB permit (`KY-S-9`), a name or a town | See below |

Mashbill and brand cards may have a **Show individual bottles** button, which privately lists every bottle on file. It keeps working on old messages.

**Distilleries and DSP numbers.** Every US distillery or bottler holds a federal (TTB) permit. The bot knows all 5,500+ of them from TTB's list, plus a growing list of the **DSP numbers** printed on labels. These are two different numbers: Buffalo Trace's label says `DSP-KY-113`, but its TTB permit is `KY-S-9`.

- **A distillery card** shows the owner, permit, DSP number if known, county and address, 🆕 if newly permitted, and the owner's other plants.
- **A DSP number card** shows which distillery it belongs to, its permit, notes on disputes or history, the label filings it was seen on, and the sources. DSP numbers come from community lists and from new label approvals, which the bot learns from daily.

### `/dsp [state] [city]`

- `/dsp` on its own shows how many plants each state has.
- `/dsp state:KY` lists every plant in a state, 20 per page with Previous and Next buttons.
- `/dsp state:KY city:Bardstown` narrows it to one town.

Lists are private, and the page buttons stop working after about 10 minutes.

---

## Reference topics: `/ref`

### `/ref topic:<name> [share]`

Quick reference topics: batch lists, BTAC releases, barrel and bottle codes, and mashbill guides (formerly the Carl-bot `!` tags).

- **Look one up:** type `/ref` and then a name, like `/ref ecbp` or `/ref stagg`. Suggestions appear as you type, matching short names, full names and nicknames (*elijah* or *pirate* find ECBP).
- **See them all:** `/ref list`, or pick **📚 Show all topics** at the top of the suggestions.
- **The old way still works:** `!ecbp`, `!stagg` and the rest still answer in the channel, with a tip pointing to `/ref`, and `!listem` shows the list.

| Group | Topics |
| --- | --- |
| Batches | `ecbp` Elijah Craig Barrel Proof · `stagg` Stagg / Stagg Jr. · `ehtbp` E.H. Taylor Barrel Proof · `parkers` Parker's Heritage · `4rosesle` Four Roses Limited Edition · `rp10` Rare Perfection 10yr |
| BTAC | `gts` George T. Stagg · `wlw` William Larue Weller · `thh` Thomas H. Handy · `sazerac` Sazerac 18 · `er17` Eagle Rare 17 · `etbtac` E.H. Taylor |
| Codes | `riro` River Roots · `shortbarrel` Shortbarrel · `willett` Willett · `jd` Jack Daniel's |
| Mashbills | `btmash` Buffalo Trace · `4roses` Four Roses recipes & yeasts |
| Spirited Reviews | `scorekey` Scoring key · `website` Website |

Topics change over time; `/ref list` always shows what's current.

### Editing topics (Manage Messages)

- **`/ref-add key:<name> category:<group> [monospace]`** opens a form to write a new topic. Keys are short, lowercase and have no spaces.
- **`/ref-edit topic:<name> [category] [monospace]`** opens the topic in a form to edit. Extra sections start with a line like `[section: Ryes]`.
- **`/ref-remove topic:<name>`** removes a topic after a confirmation.
- **`monospace:True`** shows a topic in a fixed-width font, for lined-up columns.

Topics live in `tags/tags.json`. You can also edit that file directly; the bot picks up changes on its own. Every save from Discord keeps the previous version in `tags/backups/` (the last 30).

---

## Bottle values: `/value`

- **`/value bottle:<name> [private]`** looks the bottle up on BourbonValues.com and posts a screenshot of the closest matches. Suggestions appear as you type, and shorthand works (`wlw`). When there are more matches than fit, a dropdown lets you pick one exact bottle. You can run it once every 20 seconds.
- **`/value-search query:<text> [private]`** privately lists matching bottle names, then lets you pick one to look up.
- **`/value-debug [bottle] [build_name_list]`** (bot owner only) shows what the lookup sees, for when the site changes.

If `BV_CHANNEL_IDS` is set, these commands only work in those channels. Custom shorthand goes in `data/bv_aliases.json`.

---

## Raffles

Raffles run inside threads. Winners are picked with secure randomness, and raffles survive restarts.

### Entering (everyone)

| Command | What it does |
| --- | --- |
| `/enter` | Sign up for the raffle in this thread (one entry each). You'll see your entry number. |
| `/leave` | Take your entry back out while entries are open. |
| `/entries` | Privately check that you're entered and your number. Hosts: posts the numbered entry list (no pings). |

### Hosting

| Command | What it does |
| --- | --- |
| `/raffle open [title]` | In a thread: opens a raffle there. In a channel: creates a raffle thread for you. |
| `/raffle draw [count] [close]` | Picks random winners from people who haven't won yet, and closes entries (unless `close:False`). Run it again to redraw. |
| `/raffle close` / `reopen` | Stop or restart entries. |
| `/raffle entries` | Privately see entries and winners. |
| `/raffle remove member:@x` | Remove someone's entry. |
| `/raffle reset` | Clear the raffle and start over, after a confirmation. |

Every draw posts the winners and the numbered list of everyone it was drawn from.

### Admin controls: `/raffle-admin` (Administrators)

Run these **inside the raffle thread**. Every reply is private, and nothing is posted in the thread unless you choose an option that does.

| Command | What it does |
| --- | --- |
| `/raffle-admin view` | Everyone entered, with their weight and % chance of the next pick, plus tiers, boosts and blocks |
| `/raffle-admin add member:@x` | Quietly add someone, even if entries are closed |
| `/raffle-admin remove member:@x [notify]` | Remove someone. Silent by default; `notify` can DM them or post a note in the thread. |
| `/raffle-admin block member:@x [mode] [notify]` | **Background** (default): they look entered but can never win, and are never told. **Block and tell**: removed, and told they can't enter if they try. **Unblock** undoes either one. |
| `/raffle-admin odds mode:<…> [bonus] [public]` | **Equal** (default), **Tiers**, or **Has a tier vs not** (`bonus:2` means ×2). Quiet unless `public:True`, which announces the odds and marks weighted draws. |
| `/raffle-admin tier role:@Role weight:<1-10>` | A tier role's weight in this raffle; `weight:1` removes it. A member counts at their highest-weight tier. |
| `/raffle-admin person member:@x [weight]` | Boost one person (replaces their tier weight); leave `weight` out to clear it |

- **Tiers are Discord roles,** such as your Patreon roles. In tier raffles, everyone's current roles are re-checked at each draw.
- **Equal-odds raffles** make no role lookups.
- **Your tier setup carries over:** switching a new raffle to tiers copies your last setup.

---

## Bottle and sample splits

A host posts a split card in its own thread. Members claim with buttons, and the bot shows each person what they owe, sends them payment links by DM, and tracks who has paid. The bot never handles money: payments go straight from members to the host. Pricing uses the same math as the split calculator on getspiritedreviews.com.

There are two kinds:

- **Bottle split:** the bottle is divided into 2 to 5 equal pieces, and each member claims a spot.
- **Sample split:** members pick a pour size with a button, like 2 oz, and can take more than one pour until the bottle runs out.

### Joining a split (members)

- **Bottle split:** press **🥃 Claim a spot**.
- **Sample split:** press a size button, like **2 oz · $9.00**. Each button shows that pour's full price, including materials. Sizes grey out once there isn't enough left.
- **What you get when you claim:**
  - a private reply with your total (pour + materials + shipping) and payment links
  - a DM with the same total, payment links and buttons. The Venmo and PayPal links have the amount filled in, the Venmo note is filled in with your Discord username so the host knows who paid, and the DM links back to the split thread.
- **Paying:** send the money with a link, then press **💸 I've paid**, on the card or in your DM.
  - The card marks you 🕓, and the host is told privately. Nothing is posted in the thread.
  - When the host confirms, the card marks you ✅ and you get a "confirmed" DM.
- **🧾 My total** shows what you owe and how to pay, anytime. If you claim more after paying, it asks only for the difference.
- **Your DM keeps itself up to date** when you claim more, say you've paid, or the host confirms you. You get one DM per split, not a new one for every change.
- **Leaving:** members can't leave on their own. Ask the host, who can remove you and put your claim back up for grabs.
- **Closed DMs:** if your DMs from server members are off, the bot tells you so and you use the buttons on the card instead.

On the card, each person is marked ⬜ unpaid, 🕓 says paid, or ✅ confirmed by host.

### Starting a split (anyone)

Run the command in a text channel or forum and the bot creates a thread for the split. You can also run it inside a thread you started; mods can run it in any thread. Each thread holds one split.

When you post a split, only you see a summary: totals if everything sells, and the materials to buy.

#### `/split bottle`: fixed pieces

```
/split bottle title ways:<2-5> price price_per [options]
```

| Option | Meaning |
| --- | --- |
| `title` | The bottle, e.g. Stagg Jr |
| `ways` | How many pieces, 2 to 5 |
| `price` | The price, per what you choose in `price_per` |
| `price_per` | **Per spot**, **Per oz**, **Per 2 oz**, or **Whole bottle price** (divided evenly) |
| `materials` | Cost of one new container. The original bottle holds one piece, so only `ways − 1` containers are needed, and each spot pays an equal share of them. |
| `ship_cost` | With flat shipping, charged per spot |
| `max_per_person` | Spots one person can claim, 1 to 5 (default 1) |

Example:

```
/split bottle title:Stagg Jr ways:3 price:210 price_per:Whole bottle price materials:2 shipping:Flat ship_cost:15 venmo:@your-name
```

This gives 3 spots of 8.45 oz (250 mL) at **$86.33** each: $70.00 pour + $1.33 materials + $15.00 shipping.

#### `/split samples`: members pick a size

```
/split samples title price price_per [sizes] [options]
```

| Option | Meaning |
| --- | --- |
| `title` | The bottle, e.g. ECBP C925 |
| `price` | The price, per what you choose in `price_per` |
| `price_per` | **Per oz**, or **Whole bottle price** (turned into a per-oz price) |
| `sizes` | The buttons, in oz, separated by commas, e.g. `1,2,5,10`. Default **1, 2, 3, 4**. The box suggests common sets (1,2,3,4 · 1,2,3,4,5,10 · 1,2,5,10 · 0.5,1,2 · 2,5,10), or type your own: up to 10 sizes, each up to 25 oz. Half ounces work. |
| `materials` | Cost of one sample container, added to every pour |
| `ship_cost` | With flat shipping, charged **once per person**, however many pours they take |
| `amount_oz` | How much of the bottle to sell (default: all of it) |
| `max_oz_per_person` | Most oz one person can claim (default: no limit) |

Example:

```
/split samples title:ECBP C925 price:4 price_per:Per oz materials:1 shipping:Flat ship_cost:10 paypal:paypal.me/yourname
```

The buttons read **1 oz · $5.00**, **2 oz · $9.00**, **3 oz · $13.00** and **4 oz · $17.00**. Someone who takes 2 oz and then 3 oz pays $20.00 pour + $2.00 materials + $10.00 shipping = **$32.00**.

#### Options for both

| Option | Meaning |
| --- | --- |
| `shipping` | **No shipping / local pickup** (default), **Flat** (set `ship_cost`), or **+ actual shipping** (you tell people what to add later) |
| `venmo` | Your Venmo username, e.g. `@your-name`. Payment notes are filled in with the payer's Discord username. |
| `paypal` | Your PayPal.Me name or link, e.g. `paypal.me/yourname` |
| `other_payment` | Any other way to pay, e.g. a Zelle email. Shown as text. |
| `bottle_ml` | 375, 700, 750 (default), 1000 or 1750 mL |

### Running a split (hosts)

Hosts are whoever started the split, the person who started the thread, and anyone with Manage Messages. Run these inside the split's thread.

| Command | What it does |
| --- | --- |
| `/split status` | Only you see it. Who's in and what they claimed, oz or spots claimed and left, **materials to buy** (containers × cost), shipping collected, and money ✅ confirmed, 🕓 says paid, and ⬜ not paid. |
| `/split paid member:@x [undo]` | Confirm someone's payment: the card marks them ✅ and they get a DM. Add `undo:True` to mark them unpaid again. |
| `/split remove member:@x` | Take someone out. Their spot or pours go back up for grabs, their DM says they were removed, and the thread is told what opened up (e.g. "🔓 5 oz is back up for grabs"). If they had paid or said they paid, you're reminded you may owe a refund. |
| `/split remind` | Pings everyone not yet confirmed in the thread, and sends each a fresh DM with their total and pay links. Tells you privately if anyone's DMs are closed. |
| `/split edit [options]` | Change a split after it's started; only what you fill in changes. See below. |
| `/split close` / `/split reopen` | Stop or restart claims. The claim buttons are greyed out while closed; My total and I've paid still work. |

**Changing a split: `/split edit`.** Fill in only what you want to change. The card updates, the thread gets a short "📝 The host updated this split" note, and you see the new totals privately.

| Option | Split | Notes |
| --- | --- | --- |
| `amount_oz` | Samples | Total oz available. Raise it to add more, even beyond one bottle (up to 200 oz). It can't go below what's already claimed. |
| `max_oz_per_person` | Samples | Per-person limit; `0` removes it. Existing claims stay even if they're over a lower limit. |
| `sizes` | Samples | New size buttons, e.g. `1,2,5,10`. Pours already claimed are kept. |
| `max_per_person` | Bottle | Spots one person can claim, 1 to 5 |
| `title` | Both | Renames the card and members' DMs |
| `venmo`, `paypal`, `other_payment` | Both | Type `none` to remove one. Members' DMs get the new links. |
| `price`, `materials`, `shipping`, `ship_cost` | Both | **Only before anyone claims**, so nobody's total changes after they've committed. |

Example: `/split edit max_oz_per_person:8 amount_oz:30`

**Confirming from your DMs:** when someone presses I've paid, the split's host gets a DM like "💸 @member says they've paid $32.00 for ECBP C925 (2 oz + 3 oz)" with a **✅ Confirm payment** button. Check that the money arrived, then press it. It does the same as `/split paid`, and only the split's host can use it.

### What the thread shows

- The split card, kept up to date: what's left, and who's in with ⬜ / 🕓 / ✅
- A short line for each claim, like "🥃 @member claimed 2 oz (23.36 oz left)"
- What opened up when the host removes someone
- Close, reopen and reminder messages

Totals, payment links and "I've paid" notices are never posted in the thread. They go only to the member and the host.

### How the math works

**Bottle split**, per spot:

- **Pour:** the price per spot, or per oz × the spot's size, or the whole bottle price ÷ `ways`
- **Materials:** `materials` × (`ways` − 1) ÷ `ways`, because the original bottle holds one piece
- **Shipping:** `ship_cost` per spot, with flat shipping

**Sample split**, per pour:

- **Pour:** price per oz × the pour size. A whole-bottle price is first divided by the bottle's oz (750 mL = 25.36 oz).
- **Materials:** `materials` on every pour, since each pour needs its own container
- **Shipping:** `ship_cost` added once, to each person's first pour

All amounts are rounded to the cent. Splits are saved in `splits.json`, so cards, buttons and DM buttons keep working after a restart or rebuild.

---

## Birthdays

### Members

| Command | What it does |
| --- | --- |
| `/bday set month:<month> day:<day>` | Record or change your birthday. Month and day only, no year. |
| `/bday remove` | Delete your birthday |
| `/bday upcoming` | Privately: birthdays in the next 30 days |

### Admins: `/bday-admin` (Manage Server)

| Command | What it does |
| --- | --- |
| `/bday-admin channel channel:#x` | Where announcements post. **Nothing posts until this is set.** |
| `/bday-admin time hour:<0-23>` | Announcement hour, Eastern (default 8 AM) |
| `/bday-admin set member:@x month day` | Record someone's birthday |
| `/bday-admin remove member:@x` | Delete someone's birthday |
| `/bday-admin list` | Privately: every saved birthday |
| `/bday-admin preview` | See today's announcement without posting it |

- **The announcement** is posted once a day at the set hour, pinging everyone celebrating. If the bot was offline then, it posts when it's back that day.
- **Feb 29 birthdays** are celebrated on Feb 28 in non-leap years.
- **People who have left the server** are skipped.
- **Permissions:** the bot needs Send Messages and Embed Links in the announcement channel.

---

## Suggestions: `/suggest`

### `/suggest action:<type>`

Opens a form. Suggestions are DMed to the bot owner (and posted in `REVIEW_CHANNEL_ID` if set), and the owner updates the data by hand. You can submit 3 every 5 minutes.

Types:
- **Brand to Existing Mashbill.** Spell the mashbill exactly as the bot shows it.
- **New Mashbill.**
- **New RC Code** and **Update RC Code.**
- **New NBC Code** and **Update NBC Code.**
- **/ref Topic or Command Idea.**
- **DSP Number:** the number from the label, the distillery, and where you saw it.

---

## YouTube announcements

New videos (Shorts included) from watched channels are posted automatically. Checks run every 30 minutes from 8 AM to midnight Eastern, and every minute from 1 to 3 PM. Videos uploaded overnight post at 8 AM.

| Command | Who | What it does |
| --- | --- | --- |
| `/ytalerts list` | Everyone | Which channels are watched and where each posts |
| `/ytalerts add` / `remove` | Bot owner | Start or stop watching a channel |
| `/ytalerts check` | Bot owner | Check every watched channel now |

`YOUTUBE_ALLOWED_CHANNEL_IDS` can limit which Discord channels announcements may post in.

---

## Owner tools and data files

### `/reload-data` (bot owner)

Re-reads the JSON files in `data/` and reports counts. If a file is missing or broken, it names the problem and keeps the previous data for that file. The distillery files (`dsp.json`, `dsp_numbers.json`) and `tags/tags.json` are also picked up automatically within a few minutes.

| File | What it holds | How it's updated |
| --- | --- | --- |
| `data/rc_codes.json` | Rare Character codes | By hand, then `/reload-data` |
| `data/nbc_codes.json` | NBC codes | By hand, then `/reload-data` |
| `data/mashbills.json` | Mashbills, brands and individual bottles | By hand, then `/reload-data` |
| `data/acronyms.json` | Acronyms, with aliases and notes | By hand, then `/reload-data` |
| `data/dsp.json` | Every TTB distilled spirits permit | `python3 update_dsp.py` (TTB updates weekly) |
| `data/dsp_numbers.json` | Known DSP numbers | Learned daily from new label approvals by the TTB scraper; edit by hand anytime |
| `data/bv_aliases.json` | Shorthand for `/value` | By hand |
| `tags/tags.json` | `/ref` topics | `/ref-edit` in Discord, or by hand |

The bot keeps its own state (raffles, splits, birthdays, watched YouTube channels and the BourbonValues login) in the `spirit_state` Docker volume, which survives rebuilds.

### Helper scripts (run on your computer, in the `spirit_info` folder)

- **`python3 update_dsp.py`** refreshes `data/dsp.json` from TTB's list of permittees.
- **`python3 update_dsp_numbers.py <file-or-folder>`** learns DSP numbers from saved label records. The TTB scraper runs this automatically after each daily scrape.
- **`rebuild.command`** (double-click) rebuilds and restarts the bot, then shows the last log lines.

---

## Setup and running

### Settings (`.env`)

| Setting | Required | Purpose |
| --- | --- | --- |
| `DISCORD_TOKEN` | Yes | The bot's login token |
| `OWNER_ID` | Yes | The bot owner's Discord user ID: receives suggestions, and can use the owner tools |
| `GUILD_ID` | Recommended | Your server's ID. Commands register in that server only, so changes appear instantly. |
| `REVIEW_CHANNEL_ID` | No | A channel that also receives each suggestion |
| `YOUTUBE_ALLOWED_CHANNEL_IDS` | No | Comma-separated channels that YouTube announcements may post in |
| `BV_USERNAME`, `BV_PASSWORD` | For `/value` | The BourbonValues.com login |
| `BV_CHANNEL_IDS` | No | Channels where `/value` works (empty means anywhere) |
| `GUIDE_URL` | No | Where `/help`'s guide buttons point (default https://getspiritedreviews.com/spiritbot.html) |
| `BV_MAX_CARDS` | No | Bottles per `/value` screenshot (default 8) |
| `BV_NAME_LIST_UTC_HOURS`, `BV_BUILD_NAME_LIST` | No | When the bot re-reads the full BourbonValues name list (default 9, 17 and 1 UTC) |

### Run with Docker

```bash
cp .env.example .env          # then fill it in
docker compose up -d --build  # build and start
docker compose logs -f        # look for "Logged in as ..." and "Slash commands synced ..."
```

| When you… | Run |
| --- | --- |
| Change code (any `.py` file, `requirements.txt` or the `Dockerfile`) | `docker compose up -d --build`, or double-click `rebuild.command` |
| Change `.env` | `docker compose up -d` |
| Change data files | `/reload-data` in Discord (no restart) |
| Stop the bot | `docker compose down` |

The bot is offline for about 30 seconds during a rebuild. Raffles, splits and birthdays are kept.

### How it's locked down

- **Nothing listens.** No ports are published; the bot only makes outbound connections.
- **Not root, and almost nothing is writable.** The container runs as an unprivileged user with a read-only filesystem, no Linux capabilities, and memory, CPU and process limits.
- **Your files stay safe.** `data/` is mounted read-only. The only folder on your computer the bot can write to is `tags/`, so mods can edit `/ref` topics. Everything else it saves lives in the `spirit_state` Docker volume.
- **Your token and passwords are not in the image.** They're read from `.env` when the container starts.

---

## Troubleshooting

- **A command or option is missing:** reload Discord (Ctrl+R, or Cmd+R on Mac). After a rebuild, new commands can take a moment to appear.
- **"The application did not respond":** the bot is restarting or briefly offline. Try again in a minute.
- **Two commands with the same name:** another bot registered it too. SpiritInfo's birthday commands are `/bday` for this reason.
- **The bot is crash-looping with `PermissionError`:** a file isn't readable by the bot's user. Run `chmod -R a+rX cogs data *.py` in the `spirit_info` folder, then rebuild. The `Dockerfile` also fixes permissions on every build.
- **A member says they didn't get a split DM:** their DMs from server members are probably off (Server name → Privacy Settings → Direct Messages). They can use the buttons on the split card instead, and `/split remind` tells you who couldn't be reached.
- **A split card still shows a Leave button:** it's from before the update. It goes away the next time the card changes, and pressing it just says to ask the host.
- **Lots of `TimeoutError` lines in the log:** the computer lost its internet connection. The bot keeps retrying and reconnects on its own.
- **`/value` stops working after a site change:** run `/value-debug` and adjust the `BV_*_SELECTOR` settings in `.env`.
