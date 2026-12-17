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
| `/split bottle`, `/split samples` | Everyone | Start a split with a bottle split (fixed pieces) or sample bottle (pick a size); hosts run them again in the thread to add more bottles |
| `/bday set`, `remove`, `upcoming` | Everyone | Record your birthday and see upcoming ones |
| `/review bottle`, `/review mine` | Everyone | Review a bottle (score and tasting notes) for the review sheet and website, and see yours |
| `/suggest` | Everyone | Send a correction or new info to the bot owner |
| `/ytalerts add`, `schedule`, `remove`, `list`, `check` | Manage Server | YouTube upload alerts for this server, each with its own channel and schedule |
| `/raffle …` | Raffle hosts | Open, draw, close and manage a raffle |
| `/split status`, `paid`, `remove`, `remove-bottle`, `remind`, `edit`, `close`, `reopen` | Split hosts | Manage a split: totals and materials, confirm payments, free claims, remind, change limits and amounts |
| `/ref-edit`, `/ref-add`, `/ref-remove` | Manage Messages | Edit the reference topics |
| `/raffle-admin …` | Administrators | Private raffle controls: odds, quiet adds, removals and blocks |
| `/bday-admin …` | Manage Server | Birthday channel, time and member birthdays |
| `/review-admin` | Manage Server | Named reviewers with their own columns, and the review queue channel. Mods (Manage Messages) approve reviews with buttons. |
| `/reload-data`, `/ytalerts add/remove/check`, `/value-debug` | Bot owner | Data reloads, YouTube channels, BourbonValues troubleshooting |

**Hosts** are whoever started the raffle or split, the person who started the thread, and anyone with Manage Messages. **Bot owner** is the account in `OWNER_ID`.

Which features each server gets, and in which channels, is set in `data/servers.json` (see Setup and running). You can also change who can use any command under **Server Settings → Integrations → SpiritInfo**. Discord applies this per whole command (for example all of `/bday-admin`), not per option.

---

## Who sees what

- **`/lookup` and `/ref`:** only you see the answer. The channel sees a one-line note of what you looked up, so others can run it too. Add `share:True` to post the full answer for everyone.
- **`/value`:** posts for everyone unless you add `private:True`.
- **Reviews:** your review form and `/review mine` are private. Approved reviews show on the review sheet and website with your server name, or as "Discord member" if you chose `show_name:False`.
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

**One split can hold several bottles**, each with its own settings, and it can mix both kinds:

- **Bottle split:** the bottle is divided into 2 to 5 equal pieces, and each member claims a spot.
- **Sample bottle:** members pick a pour size with a button, like 2 oz, and can take more than one pour until the bottle runs out.

Everything is on **one split card**: each bottle is listed with its own buttons right under it, and **🧾 My total** and **💸 I've paid** at the bottom cover the whole split. **Shipping is charged once per person** for the whole split, and each person has **one combined total**.

### Joining a split (members)

- **Bottle split:** press **🥃 Claim a spot** under that bottle.
- **Sample bottle:** press a size button under that bottle, like **2 oz · $9.00**. Each button shows that pour's price, including its container. Sizes grey out once there isn't enough left, or if they're over that bottle's per-person limit.
- **Claim from as many bottles as you like.** Your total covers everything you claimed, with shipping added once.
- **What you get when you claim:**
  - a private reply with your total, listed per bottle, plus shipping and payment links
  - a DM with the same total, payment links and buttons. The Venmo and PayPal links have the amount filled in, the Venmo note is filled in with your Discord username so the host knows who paid, and the DM links back to the split thread.
- **Paying:** send the money with a link, then press **💸 I've paid**, on the card or in your DM. That covers everything you've claimed so far.
  - The card marks you 🕓, and the host is told privately. Nothing is posted in the thread.
  - When the host confirms, the card marks you ✅ and you get a "confirmed" DM.
- **🧾 My total** shows what you owe and how to pay, anytime. If you claim more after paying, it asks only for the difference.
- **Your DM keeps itself up to date** when you claim more, say you've paid, or the host confirms you. You get one DM per split, not a new one for every change.
- **Leaving:** members can't leave on their own. Ask the host, who can remove you from one bottle or the whole split and put your claim back up for grabs.
- **Closed DMs:** if your DMs from server members are off, the bot tells you so and you use the buttons on the card instead.

On the card, each person is marked ⬜ unpaid, 🕓 says paid, or ✅ confirmed by host.

### Starting a split and adding bottles (hosts)

- **Start a split:** run `/split bottle` or `/split samples` in a text channel or forum, and the bot creates a thread with the split card. You can also run it inside a thread you started; mods can run it in any thread. The server may limit which channels splits can be started in; if so, the bot tells you where.
- **Add more bottles:** run `/split bottle` or `/split samples` again **inside the split's thread**. Each run adds one bottle to the same card. Only hosts can add bottles.
- **Whole-split settings** (`name`, `shipping`, `ship_cost`, `venmo`, `paypal`, `other_payment`) are set when you start the split. Shipping can only change before anyone claims; payment details can change anytime (and can be given again when adding a bottle).
- **How many bottles fit:** Discord limits how many buttons one message can have, so a card holds about **5 sample bottles** with 4 sizes each, or up to **11 bottle splits**, or a mix. If a bottle won't fit, the bot says so; start another split for it, or use fewer sizes.

When you start a split or add a bottle, only you see a summary: totals if it all sells, and the materials to buy.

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
| `max_per_person` | Spots one person can claim, 1 to 5 (default 1) |
| `bottle_ml` | 375, 700, 750 (default), 1000 or 1750 mL |

Example:

```
/split bottle title:Stagg Jr ways:3 price:210 price_per:Whole bottle price materials:2 name:December splits shipping:Flat ship_cost:10 venmo:@your-name
```

This gives 3 spots of 8.45 oz (250 mL) at **$71.33** each ($70.00 pour + $1.33 materials), plus $10 shipping once per person.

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
| `amount_oz` | How much to sell, in oz (default: the whole bottle) |
| `max_oz_per_person` | Most oz of this bottle one person can claim (default: no limit) |
| `bottle_ml` | 375, 700, 750 (default), 1000 or 1750 mL |

Example, run inside the split's thread to add it:

```
/split samples title:ECBP C925 price:4 price_per:Per oz materials:1
```

The buttons read **1 oz · $5.00**, **2 oz · $9.00**, **3 oz · $13.00** and **4 oz · $17.00**. Someone who takes a Stagg Jr spot and 2 oz of ECBP pays $71.33 + $9.00 + $10.00 shipping = **$90.33**.

#### Whole-split options (when starting a split)

| Option | Meaning |
| --- | --- |
| `name` | A name for the whole split, shown at the top of the card (default: the first bottle's title) |
| `shipping` | **No shipping / local pickup** (default), **Flat** (set `ship_cost`), or **+ actual shipping** (you tell people what to add later) |
| `ship_cost` | With flat shipping, charged **once per person** for the whole split, however many bottles and pours they take |
| `venmo` | Your Venmo username, e.g. `@your-name`. Payment notes are filled in with the payer's Discord username. |
| `paypal` | Your PayPal.Me name or link, e.g. `paypal.me/yourname` |
| `other_payment` | Any other way to pay, e.g. a Zelle email. Shown as text. |

### Running a split (hosts)

Hosts are whoever started the split, the person who started the thread, and anyone with Manage Messages. Run these inside the split's thread. Where a command takes a `bottle`, pick it from the list that pops up.

| Command | What it does |
| --- | --- |
| `/split status` | Only you see it. For each bottle: what's claimed and left, and **materials to buy** (containers × cost). Then shipping collected, money ✅ confirmed, 🕓 says paid and ⬜ not paid, and each person's claims and total. |
| `/split paid member:@x [undo]` | Confirm someone's payment for everything they claimed: the card marks them ✅ and they get a DM. Add `undo:True` to mark them unpaid again. |
| `/split remove member:@x [bottle]` | Take someone out of one bottle, or out of the whole split if you leave `bottle` empty. Their spot or pours go back up for grabs and the thread is told what opened up. Their shipping charge is dropped only when they're out of every bottle. If they had paid or said they paid, you're reminded you may owe a refund. |
| `/split remove-bottle bottle` | Take a bottle off the split. Only while nobody has claimed from it (remove them first), and not the split's only bottle. |
| `/split remind` | Pings everyone not yet confirmed in the thread, and sends each a fresh DM with their total and pay links. Tells you privately if anyone's DMs are closed. |
| `/split edit [bottle] [options]` | Change the split or one of its bottles after it's started; only what you fill in changes. See below. |
| `/split close` / `/split reopen` | Stop or restart claims for the whole split. The claim buttons are greyed out while closed; My total and I've paid still work. |

**Changing a split: `/split edit`.** Fill in only what you want to change. For bottle options, pick the `bottle` (you can skip it if the split has only one). The card updates, the thread gets a short "📝 The host updated this split" note, and you see the new totals privately.

| Option | Applies to | Notes |
| --- | --- | --- |
| `name` | Whole split | Renames the card and members' DMs |
| `title` | A bottle | Renames that bottle |
| `amount_oz` | A sample bottle | Total oz available. Raise it to add more, even beyond one bottle (up to 200 oz). It can't go below what's already claimed. |
| `max_oz_per_person` | A sample bottle | Per-person limit; `0` removes it. Existing claims stay even if they're over a lower limit. |
| `sizes` | A sample bottle | New size buttons, e.g. `1,2,5,10`. Pours already claimed are kept. |
| `max_per_person` | A bottle split | Spots one person can claim, 1 to 5 |
| `price`, `materials` | A bottle | **Only before anyone claims from that bottle**, so nobody's total changes after they've committed. |
| `venmo`, `paypal`, `other_payment` | Whole split | Type `none` to remove one. Members' DMs get the new links. |
| `shipping`, `ship_cost` | Whole split | **Only before anyone claims.** |

Example: `/split edit bottle:ECBP C925 max_oz_per_person:8 amount_oz:30`

**Confirming from your DMs:** when someone presses I've paid, the split's host gets a DM like "💸 @member says they've paid $90.33 for December splits (Stagg Jr spot #1 · ECBP C925 2 oz)" with a **✅ Confirm payment** button. Check that the money arrived, then press it. It does the same as `/split paid`, and only the split's host can use it.

### What the thread shows

- The split card, kept up to date: every bottle, what's left, and who's in with ⬜ / 🕓 / ✅. If a bottle has a very long list of people, the card shortens it and `/split status` has everyone.
- A short line for each claim, like "🥃 @member claimed 2 oz of ECBP C925 (23.36 oz left)"
- A note when a bottle is added or taken off
- What opened up when the host removes someone
- Close, reopen and reminder messages

Totals, payment links and "I've paid" notices are never posted in the thread. They go only to the member and the host.

### How the math works

**Bottle split**, per spot:

- **Pour:** the price per spot, or per oz × the spot's size, or the whole bottle price ÷ `ways`
- **Materials:** `materials` × (`ways` − 1) ÷ `ways`, because the original bottle holds one piece

**Sample bottle**, per pour:

- **Pour:** price per oz × the pour size. A whole-bottle price is first divided by the bottle's oz (750 mL = 25.36 oz).
- **Materials:** `materials` on every pour, since each pour needs its own container

**Shipping:** `ship_cost` once per person for the whole split, added the first time they claim anything.

All amounts are rounded to the cent. Splits are saved in `splits.json`, so cards, buttons and DM buttons keep working after a restart or rebuild. Splits started before multi-bottle support are converted automatically and get a new card the first time anything changes; what people owe stays the same.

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

## Member reviews: `/review`

Members can review bottles from Discord, and their reviews go onto the Spirited Reviews sheet and from there onto getspiritedreviews.com. There are two kinds of reviewer:

- **Community reviews (everyone):** each review waits for a mod to approve it, then goes on the sheet's **Community reviews** tab. The website shows a **Community** average under each bottle's name and every member's notes in its **Tasting notes**.
- **Named reviewers (people an admin picks):** their reviews go in **their own columns** on the main sheet, next to the crew and guests, and the website shows them as a guest. Their columns are added to the sheet automatically with their first review, so nothing has to be set up ahead of time.

### Writing a review (everyone)

| Command | What it does |
| --- | --- |
| `/review bottle bottle:<name> [show_name]` | Start typing a bottle and pick it from the list. A form opens for your **score out of 10** (like 7.5) and your **nose**, **palate**, **finish** and **overall** notes (all optional). |
| `/review mine` | Only you see it. Your reviews and whether each is waiting, approved or not approved. |

- **Which bottles:** the list has every bottle on the review sheet that the crew or a guest has scored, including ones the website hasn't published yet. Planned bottles nobody has scored yet aren't listed. The list refreshes from the sheet every 10 minutes, so new bottles show up on their own; no rebuild needed. Community reviews of a bottle the website hasn't published yet show on the site once it's published.
- **A bottle that isn't listed:** pick **➕ Not listed** to review it anyway (community reviews only). It's saved, but only shows on the website once the crew reviews that bottle.
- **Your name:** the website shows your server name with your review. Add `show_name:False` to show "Discord member" instead.
- **Changing a review:** review the same bottle again. The form opens with your earlier review filled in, and once the new one is approved it replaces the old one.
- **What happens next:** you get a DM when a mod approves your review (or doesn't, with their reason). The website picks up approved reviews at its next update, twice a day.

### Approving reviews (mods)

Reviews waiting for approval are posted in the **review queue channel** with **✅ Approve** and **✖️ Reject** buttons. Anyone with Manage Messages can use them.

**DM alerts:** each new **community** review is also sent to the bot owner as a DM, with the same **✅ Approve** and **✖️ Reject** buttons, so it shows up as a notification and can be handled right there. Whichever copy someone uses first, the other copies update to show it's been handled. Admins turn these DMs on or off for themselves with `/review-admin alerts`. Reviews from named reviewers don't send DMs.

- **Approve** adds the review to the sheet and DMs the member.
- **Reject** asks for an optional reason, which is sent to the member.
- If the same member sends a newer review of the same bottle before it's approved, the older one is marked as replaced.
- Reviews from **trusted** named reviewers skip the queue; a copy is still posted there so mods can see them.

### Named reviewers (admins): `/review-admin`

These need Manage Server by default.

| Command | What it does |
| --- | --- |
| `/review-admin add member:@x column:<name> [trusted]` | Make someone a named reviewer. Their score goes in the `<name>` column and their notes in `<name>_notes` (e.g. `boggzilla` and `boggzilla_notes`), and the website shows them as a guest named after the column (Boggzilla). With `trusted:True` (the default) their reviews go straight onto the sheet; with `trusted:False` they wait for approval like everyone else. |
| `/review-admin remove member:@x` | Make them a community reviewer again. Their columns and earlier scores stay on the sheet. |
| `/review-admin list` | Named reviewers, reviews waiting for approval (with links), the queue channel, who gets DM alerts, and whether the Google Sheet is connected. |
| `/review-admin alerts on:True/False` | Get (or stop getting) a DM for each new community review, with Approve and Reject buttons in the message. The bot owner gets them until they turn them off. |
| `/review-admin queue-channel` | Run it in the channel where reviews should wait for approval: a mods-only channel. Until it's set, they go to the bot owner's DMs. |

- **Column names:** lowercase letters, numbers and underscores, like `boggzilla` or `spirit_sam`. Names the sheet already uses for something else (like `name`, `price` or `rye`) aren't allowed. You can pick an existing guest's column, like `josh`, to let that person add their own scores.
- **Named reviewers must pick a bottle from the list**, because their score goes on that bottle's row of the main sheet. Reviewing the same bottle again replaces their score there.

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

New videos (Shorts included) from a YouTube channel are posted in a Discord channel automatically. Each **alert** connects one YouTube channel to one Discord channel, with **its own schedule**, so each server (and each channel) can be set up differently. The same YouTube channel can have alerts in several channels and servers.

| Command | Who | What it does |
| --- | --- | --- |
| `/ytalerts add youtube:<@handle or URL> post_channel:#channel [label] [schedule options]` | Manage Server | Start an alert in this server |
| `/ytalerts schedule alert:<pick> [schedule options]` | Manage Server | Change when an alert checks |
| `/ytalerts remove alert:<pick>` | Manage Server | Stop an alert |
| `/ytalerts list` | Manage Server | This server's alerts and their schedules |
| `/ytalerts check` | Manage Server | Check this server's alerts now, whatever their schedules |

**Schedule options** (all Eastern time, and all optional):

| Option | Default | Meaning |
| --- | --- | --- |
| `start_hour`, `end_hour` | 8 and 24 | Check between these hours (0-23; 24 means midnight) |
| `every` | 30 minutes | How often to check between those hours: 5, 10, 15, 30 or 60 minutes |
| `fast_start`, `fast_end` | 13 and 15 | Check every minute between these hours, for upload times you expect. Set both to 0 for no fast checks. |

Videos uploaded while an alert isn't checking post at its next check. The first check after adding an alert only notes the latest video, so the backlog isn't posted. Each server's admins manage their own server's alerts; the bot owner can manage any.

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

### Sharing a split with another server: `/split-mirror` (admins)

Not in the member guides on purpose. A split can show up in a second server the bot is in: both servers get the same card, claims from either one come out of the same spots and oz, and each person still has one total, one DM and one payment.

1. In the split's thread, run `/split-mirror`. Only you see the reply, which has the split's **code**.
2. In the other server, go to the channel where the split should show up and run `/split-mirror code:<the code>`. The bot makes a thread there with the same card.
3. To stop showing it there, run `/split-mirror stop:True` in that thread. Claims already made there still count.

- **Who can use it:** the split's host, server admins (it's hidden from everyone else), and the bot owner.
- **Names:** while a split is shared, cards and thread messages show members' names in bold instead of @mentions, since people in one server can't be mentioned in the other. The footer says it's shared with another server.
- **What's shared:** claim messages and host updates go to both threads. Each member's DM links to the card in the server where they claimed, and `/split remind` pings each person in their own server's thread.
- **Host commands** (`/split status`, `paid`, `remove`, `edit` and so on) work in either thread, and the host's Confirm payment DMs work as usual.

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
| `GUILD_ID` | Without `data/servers.json` | Your servers' IDs, comma-separated. Commands register in those servers only, so changes appear instantly. With `data/servers.json`, its servers are used instead. |
| `REVIEW_CHANNEL_ID` | No | A channel that also receives each suggestion |
| `YOUTUBE_ALLOWED_CHANNEL_IDS` | No | Without `data/servers.json`: channels YouTube alerts may post in (comma-separated). With it, each server's `youtube` setting decides. |
| `BV_USERNAME`, `BV_PASSWORD` | For `/value` | The BourbonValues.com login |
| `BV_CHANNEL_IDS` | No | Channels where `/value` works (empty means anywhere). Applies on top of `data/servers.json`. |
| `SPLIT_CHANNEL_IDS` | No | Without `data/servers.json`: channels or categories where splits can be started, comma-separated (empty means anywhere). With it, each server's `split` setting decides. |
| `GUIDE_URL` | No | Where `/help`'s guide buttons point (default https://getspiritedreviews.com/spiritbot.html) |
| `GOOGLE_SERVICE_ACCOUNT_FILE` | For `/review` approvals | The Google service account key, as a path inside the container (default `/app/secrets/google-service-account.json`). See Reviews: Google Sheets setup. |
| `REVIEW_SHEET_ID`, `REVIEW_COMMUNITY_TAB`, `REVIEW_EMBARGO_DAYS` | No | The review sheet (default: the website's), its community tab (default `Community reviews`), and how many days recent unscored rows stay out of `/review`'s list (default 2; scored rows are always listed) |
| `BV_MAX_CARDS` | No | Bottles per `/value` screenshot (default 8) |
| `BV_NAME_LIST_UTC_HOURS`, `BV_BUILD_NAME_LIST` | No | When the bot re-reads the full BourbonValues name list (default 9, 17 and 1 UTC) |

### Servers and channels: `data/servers.json`

This file decides which features each Discord server gets, and in which channels. Each server has a block with its ID, a name and its features. Each feature is set to one of:

- `"all"`: every channel
- `"off"`: not in this server. Its commands don't even show up there.
- a list of channel or category IDs, like `["1437877003125784707", "1498084361466019962"]`. A category covers every channel in it, and threads count as their parent channel.

| Feature | What it covers |
| --- | --- |
| `lookup` | `/lookup`, `/dsp` |
| `ref` | `/ref` and the `!topic` tags |
| `ref-edit` | `/ref-add`, `/ref-edit`, `/ref-remove`. Topics are shared by every server, so you may want this in one server only. |
| `value` | `/value`, `/value-search` |
| `raffle` | `/raffle`, `/raffle-admin`, `/enter`, `/leave`, `/entries` |
| `bday` | `/bday`, `/bday-admin`, and the daily announcements. Each server keeps its own birthdays, channel and time. |
| `split` | `/split` and `/split-mirror`: where splits can be started. A thread that already has a split always works. |
| `review` | `/review`, `/review-admin` |
| `suggest` | `/suggest` |
| `youtube` | Where YouTube alerts may post (the `/ytalerts` commands work anywhere for admins) |
| `help` | `/help`, which only lists the features that are on in that server |

- **Channel lists** apply right away, with no restart.
- **Turning a feature on or off, or adding a server,** changes which commands Discord shows, so restart the bot afterwards: `cd ~/Documents/projects/spirit_info && docker compose restart` (no rebuild needed).
- **Adding a server:** invite the bot, right-click the server's icon and choose **Copy Server ID** (Developer Mode must be on), and add a block for it.
- **Mistakes are safe:** if the file has a typo, the bot keeps using the last good version and says so in its log. Check the file at jsonlint.com if needed.
- **When someone uses a command in the wrong channel,** only they see a reply saying where it works. The bot owner can use anything anywhere.
- **Without this file,** the bot works the old way: every feature everywhere in the `GUILD_ID` servers, limited by `SPLIT_CHANNEL_IDS`, `BV_CHANNEL_IDS` and `YOUTUBE_ALLOWED_CHANNEL_IDS`.

The settings at the top of the file explain the same things, so you can edit it without this page.

### Reviews: Google Sheets setup

`/review` works as soon as the bot is rebuilt (members can submit, and reviews wait in the queue), but approving a review needs the bot to be able to write to the review sheet. That takes a Google **service account**: a robot Google account with its own key file. It's free, and you only do this once.

1. **Create a project.** Go to [console.cloud.google.com](https://console.cloud.google.com), sign in with your Google account, and create a project (any name, e.g. SpiritInfo).
2. **Turn on the Sheets API.** In the search bar, find **Google Sheets API**, open it and click **Enable**.
3. **Create the service account.** Go to **IAM & Admin → Service Accounts → Create service account**. Name it something like `spiritinfo-reviews`, click **Create and continue**, skip the optional role and user steps, and click **Done**.
4. **Download its key.** Click the new service account, open the **Keys** tab, and choose **Add key → Create new key → JSON → Create**. A `.json` file downloads.
5. **Put the key in the bot's folder.** Rename the file to `google-service-account.json` and move it into the `secrets` folder in `spirit_info`. Then make it readable by the bot in Terminal:
   ```
   chmod a+r ~/Documents/projects/spirit_info/secrets/google-service-account.json
   ```
   The `secrets` folder is kept out of git and out of the Docker image; the bot gets it read-only. Never share or commit this file.
6. **Share the sheet with it.** Copy the service account's email (it ends in `iam.gserviceaccount.com`; it's also in the key file as `client_email`). Open the review sheet, click **Share**, paste the email, choose **Editor**, untick **Notify people**, and click **Share**.
7. **Rebuild the bot** (double-click `rebuild.command`), then run `/review-admin list`: it should say **Google Sheets: connected**. Approve a test review to check it lands on the sheet.

If Google says key creation is disabled for your organization, use a personal Google account for the project; it only needs Editor access to the one sheet.

Settings (all optional, in `.env`): `GOOGLE_SERVICE_ACCOUNT_FILE` (default `/app/secrets/google-service-account.json`, the path inside the container), `REVIEW_SHEET_ID` (default: the website's review sheet), `REVIEW_COMMUNITY_TAB` (default `Community reviews`; the bot creates the tab with its first approved community review) and `REVIEW_EMBARGO_DAYS` (default 2: unscored rows dated within this many days, or in the future, are left out of `/review`'s list; scored rows are always listed).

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
