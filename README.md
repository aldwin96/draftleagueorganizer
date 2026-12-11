# Pokémon Draft League

A website for running Pokémon draft leagues. Organizers set up a league, coaches register and draft live, and everyone else can watch. It runs as a single static page (`index.html`) on GitHub Pages, with a Supabase database behind it.

> Status: built and tested by hand through several test drafts. Auction drafts are built but not yet tested in a real draft. In-app council voting is not built yet (see [Roadmap](#roadmap)).

## Contents

- [What it does](#what-it-does)
- [How it works](#how-it-works)
- [Roles and codes](#roles-and-codes)
- [Draft formats and rules](#draft-formats-and-rules)
- [Pages and tabs](#pages-and-tabs)
- [Setup guide](#setup-guide)
- [Running a league](#running-a-league)
- [Database overview](#database-overview)
- [Security notes](#security-notes)
- [Updating the site](#updating-the-site)
- [Troubleshooting](#troubleshooting)
- [Roadmap](#roadmap)
- [Credits](#credits)

## What it does

- **Snake drafts** with a live draft room that updates for everyone without refreshing.
- **Three pricing formats:** tier list, semi-point tiers (budget), and point draft (a price per Pokémon).
- **Rosters with a minimum and maximum size.** Coaches may finish early once they reach the minimum.
- **Pick timer with automatic skips.** Skipped coaches keep an "owed" pick they can use later, and the organizer can fill it for them.
- **Organizer controls:** pause and resume, undo, remove a wrongly drafted Pokémon (the coach gets a skipped pick), mark a coach done, and finish or reopen a league.
- **Coach approval.** A join code only registers someone. The organizer approves them and sends them a personal draft code.
- **Team data tab:** stats, abilities, speed range, and a weakness and resistance table for any team.
- **Special forms and gender forms** (Mega, Gigantamax, Primal, Eternamax, regional forms, Male/Female variants) are separate entries with their own types, stats, abilities, and sprites.
- **Spectator view** that never needs a login.
- Two or more leagues can run at the same time without affecting each other.

## How it works

| Piece | What it is |
| --- | --- |
| `index.html` | The whole website: HTML, CSS, and JavaScript in one file. No build step. |
| GitHub Pages | Hosts `index.html` for free. |
| Supabase | Postgres database, Realtime updates, and the SQL functions that hold all the draft rules. |
| PokéAPI | Source of Pokémon names, types, stats, abilities, and sprites. Loaded once by the admin, not on every visit. |

There is no server of our own. The browser talks to Supabase directly with the **publishable (anon) key**, which is safe to expose. All rules (turn order, budgets, tier limits, timers, permissions) are enforced inside the database by SQL functions, so a modified page cannot cheat.

Live updates come from Supabase Realtime. Each open league page also polls every 20 seconds as a backup and asks the database to apply any expired timers.

### Page addresses

The site uses `#` routes on one page:

| Address | Purpose |
| --- | --- |
| `#/` | Home: enter any code |
| `#/admin` | Admin: invites and one-time data loading |
| `#/create` | Create a league with an invite code |
| `#/l/<slug>` | A league (shows your role if signed in) |
| `#/s/<slug>` | Spectator view, ignores any saved login |
| `#/j/<join code>` | Registration form for coaches |
| `#/c/<draft code>` | A coach's personal link |

## Roles and codes

| Who | How they get in | What they can do |
| --- | --- | --- |
| **Admin** | The admin password stored in the database | Make invite codes, see which league used each invite, load Pokémon data |
| **Organizer (TO)** | Creates a league with an **invite code** and receives an **organizer code** | Everything in Manage for their league only |
| **Coach** | Registers with a **join code**, is approved by the organizer, then signs in with a **draft code** | Draft for their own team, on their own turn (or with their own skipped picks) |
| **Spectator** | Opens the spectator link | Watch the draft and read Team data |

Notes:

- Logins are remembered per browser tab, so you can keep an organizer tab and a coach tab open side by side.
- A draft code only opens the draft room. The Manage tab appears only for the organizer code.
- Joining does not sign anyone in. The coach is sent back to the home page and waits for approval.

## Draft formats and rules

### Order and turns

- Snake order, randomized when the organizer starts the draft. The order reverses each round.
- The number of rounds equals the maximum roster size. Coaches who are finished (full, done, or unable to afford anything) are passed over silently without a skip.

### Timer, skips, and pausing

- Each turn has a time limit. When it runs out the coach is skipped and the next coach is on the clock.
- A skip becomes an **owed pick**. The skipped coach can use it later out of turn, and the organizer can fill it for them at any time.
- Skips are applied by any open page that asks the database to check the clock, and also by the next pick. If no one has the league open, the skips are applied from the real deadlines as soon as someone does.
- Pause stops the clock; resume adds the paused time back.

### Rosters

- **Maximum roster size:** how many rounds are drafted.
- **Minimum roster size** (optional, defaults to the maximum): coaches must be able to reach it. Once at the minimum, a coach can press **I'm finished drafting**.
- The organizer can mark any coach done and reopen them.

### Formats

1. **Tier list.** Tiers (S, A, B, and so on) with an optional pick limit per tier. Unranked Pokémon cannot be drafted.
2. **Semi-point tiers.** Tiers carry points, for example `S:30:2` is 30 points with at most 2 per coach. Every coach gets the same budget. A pick must be affordable and must leave enough points to still reach the minimum roster, using the cheapest Pokémon and tier limits that remain. If the minimum roster becomes unreachable, that rule is relaxed so the draft cannot get stuck. Pokémon in a tier without points cannot be drafted.
3. **Point draft.** Each Pokémon has its own price. The organizer pastes final prices (for example from a Google Sheet where the council voted). Pokémon with no price cannot be drafted. Optional **price limits** such as `19:2` mean "at most 2 Pokémon priced 19 or more per coach". The minimum-roster check uses the cheapest remaining Pokémon and ignores price limits (a known simplification).

Alternate forms are priced and ranked separately from their base Pokémon.

### Auction draft
Pick "Auction draft" as the format (when creating the league or in Manage). It uses the price list: each Pokémon's price is its minimum bid, and a name pasted with no price (or 0) uses the default minimum bid.

- Coaches take turns nominating (snake or repeating order). Nominating places the opening bid.
- "Lots open at once" sets how many auctions can run together: 1 for a fast live draft, more for a slow draft. The next coach can nominate whenever a slot is free.
- Timers: time to nominate, bid time per lot, and the time left after a new bid (open bidding: if less time is left, the clock goes back up to it). Durations are typed like 45s, 5m, 2h or 1d.
- Open bidding uses auto-bids: a coach types their max and the site bids for them one minimum raise at a time. The price shown is one raise above the runner-up's max. Ties go to whoever set that max first.
- Blind bidding: one hidden bid per coach (changeable until close), fixed timer, highest bid wins and pays it, ties go to the earlier bid.
- Budget: points of won Pokémon plus current leading bids count as spent. A coach must also keep the default minimum bid for each remaining minimum-roster slot. Blind bids are checked when the lot closes; an unaffordable bid is skipped. A lot with no valid bid returns to the pool.
- If the nominator runs out of time: skip, or auto-nominate a random affordable Pokémon at its minimum bid (optional BST range, special forms on or off).
- Organizer: pause/resume (lot clocks stop), close a lot now, cancel a lot, skip the nominator, give a Pokémon directly at a price, undo the last sale or remove any sale (points refunded), and bid for any coach (useful in live drafts run from one screen).
- Timestamps come from the database clock; each screen corrects for its own clock. Late bids are refused by the database. Lots close and the next nomination starts the next time any page checks in (every few seconds while someone has the draft open).

## Pages and tabs

### Draft room
- Clock banner: who is on the clock, time left, who is next, and the maximum a coach can spend this pick (budget formats).
- Layout: in landscape (820px wide or more) the screen splits 35:65, with the clock and coaches on the left and the Pokémon board on the right; each side scrolls on its own. In portrait the coaches sit in a short scrolling box above the board. The clock and the board's search bar stay pinned.
- Team rosters as compact one-line cards (name, roster count, points left, owed picks). Tap a card to open the full roster. The coach on the clock is listed first and opened; your own team is open too. "Open all / Close all" toggles every card.
- Searchable board with filters (tier, type), sorting (A-Z with special forms first, dex number, tier, price), and two views: tier columns (default) or chips.
- Drafted Pokémon stay on the board, crossed out under a "Drafted" divider.
- Point drafts add: one column per price, a jump-to-price bar, hide-sold-out, and affordable-only.
- Special forms get a tinted background and a MEGA / G-MAX / PRIMAL / E-MAX label.
- A confirm bar at the bottom prevents misclicks.
- In tier/price columns view, a slider above the board scrolls it sideways.

### All teams
- Every coach as a card: logo, team and coach name, roster sorted by price or tier (empty rows for open slots), roster count, and points left in budget formats. The coach on the clock is highlighted.

### Team data
- Stats table with averages (click headers to sort), types covered, draft order, abilities, speed range, and a weakness and resistance table with colored totals.
- Toggles: show base forms instead of special forms, allow 0 IVs (affects the low end of the speed range), and count ability-based immunities and resistances (Levitate, Lightning Rod, Water Absorb, Flash Fire, and others).
- Speed range is level 50. The low end is 0 EVs with a hindering nature, the high end is 252 EVs with a boosting nature, and IVs are 31 unless "Allow 0 IVs" is on.

### Manage (organizer only)
- League settings: name, format, roster sizes, budget, price limits, seconds per pick.
- Registrations waiting for approval, approved coaches with copyable draft codes, logo upload, mark done, remove.
- Tiers and pasted lists (`Name - Tier` or `Name - Price`, or two columns copied from Google Sheets), plus a searchable list with a generation filter, a forms toggle, and an optional pasted "format list" that limits what the list shows.
- Draft controls: start, pause, resume, undo, reset, finish league.
- Drafted Pokémon list with removal.
- Copy buttons: all coaches with draft codes and links, the tier list, or `Name - Tier` lines.

### Admin
- Make and list invite codes (shows the league name, its status, and a spectator link).
- **Load Pokémon and types** and **Load stats and abilities**, each run once (see setup).

## Setup guide

You need free accounts on GitHub and Supabase. Everything can be done from a browser.

### 1. Supabase project
1. Create a project at [supabase.com](https://supabase.com).
2. In **Project Settings > API**, copy the **Project URL** and the **publishable (anon) key**. Never use or share the `service_role` or secret key anywhere in this project.

### 2. Database
Run the SQL in the Supabase **SQL Editor**. The schema was built in stages. The stages, in order:

1. Tables, row-level security, and realtime (a `logos` storage bucket was created at first but is no longer used)
2. Backend functions (invites, leagues, coaches, picks, admin)
3. Coach approval and draft codes
4. Timer skips and owed picks
5. Pause, remove pick, undo
6. Semi-point tiers, roster minimums, finished coaches
7. Finish league and the admin invite list
8. Stats and abilities columns
9. Point draft and price limits

> **Gap to fix:** the SQL currently lives only in the project's chat history, not in this repository. Before relying on this README for a fresh install, add a consolidated `supabase/schema.sql` file here (see [Roadmap](#roadmap)).

After the SQL, set your admin password by running the statement below once, with your own long phrase. Do not share it and do not commit it.

```sql
insert into app_settings(key, value) values ('admin_secret', 'YOUR-LONG-PRIVATE-PHRASE')
on conflict (key) do update set value = excluded.value;
```

### 3. The website
1. Create a GitHub repository and add `index.html` (use **Add file > Upload files**).
2. Open `index.html` and replace the two placeholders near the top of the script:

   ```js
   const SB_URL = "PASTE_YOUR_SUPABASE_URL_HERE", SB_KEY = "PASTE_YOUR_PUBLISHABLE_KEY_HERE";
   ```

3. In the repository go to **Settings > Pages**, choose **Deploy from a branch**, pick `main` and `/ (root)`, and save.
4. After a minute or two GitHub shows the site address.

### 4. First run
Open `<your site>/#/admin`, enter the admin password, then:

1. Press **Load Pokémon and types** (fetches all Pokémon, forms, sprites, and types from PokéAPI).
2. Press **Load stats and abilities** (takes a minute or two; run it again if the final count is short).
3. Press **Make invite code** and give the code to an organizer.

## Running a league

**Organizer**
1. Open `#/create`, enter the invite code, and choose the format, roster sizes, and budget. Save the organizer code and join code that appear.
2. Sign in on the home page with the organizer code and open **Manage**.
3. Set up tiers (and points) or paste prices, then **Save tiers and Pokémon**.
4. Share the join code with coaches. Approve each registration and send them their draft code (use the copy-all button).
5. Start the draft.

**Coach**
1. Open the home page, enter the join code, and fill in name, team name, and optional logo.
2. Wait for the organizer's approval, then enter your draft code on the home page.
3. On your turn, tap a Pokémon and confirm.

**Spectators** use the spectator link shown in Manage.

## Database overview

Tables (all have row-level security; the public can read, only the SQL functions can write):

| Table | Purpose |
| --- | --- |
| `leagues` | One row per league: settings, status, turn pointer, timer, pause and finished flags |
| `league_codes` | Organizer and join codes (not publicly readable) |
| `creator_invites` | Invite codes made by the admin (not publicly readable) |
| `tiers` | Tier names, order, pick limits, points |
| `coaches` | Coaches, team names, logos, draft position, pending or approved, done flag |
| `coach_tokens` | Draft codes (not publicly readable) |
| `pokemon` | All Pokémon and forms with types, stats, abilities, sprite, species number |
| `league_pokemon` | Which Pokémon are in a league, with tier or price |
| `picks` | Every pick, in order |
| `skips` | Owed (skipped or removed) picks |
| `app_settings` | The admin password (not publicly readable) |

The browser calls these functions (grouped by who may use them):

- **Anyone:** `whoami`, `join_league`, `tick_league`
- **Coach (draft code):** `make_pick`, `claim_skipped`, `finish_draft`
- **Organizer (organizer code):** `add_coach`, `approve_coach`, `list_coach_codes`, `update_coach`, `remove_coach`, `save_settings`, `save_pool`, `save_prices`, `start_draft`, `manual_pick`, `undo_pick`, `remove_pick`, `reset_draft`, `pause_draft`, `resume_draft`, `set_coach_done`, `finish_league`, `reopen_league`
- **Invite holder:** `create_league`
- **Admin (password):** `admin_make_invite`, `admin_list_invites`, `admin_seed_pokemon`, `admin_seed_types`, `admin_seed_stats`

Internal helpers (not callable from the browser): `new_code`, `check_admin`, `league_of_to`, `advance_expired`, `coach_finished`, `open_skips`, `finalize_if_done`, `check_pick`, `fill_cost`, `fill_cost_pt`, `cheapest_option`, `fill_skip`.

## Security notes

- Only the publishable key is in the page. That is by design.
- All writes go through `security definer` functions that check a code first. Codes are long random values; treat them like passwords. Anyone who has an organizer code controls that league.
- Coach names, team names, logos, picks, and pending registrations are publicly readable, because the spectator view needs them.
- There is no rate limiting on code or admin-password guesses. Use a long admin phrase.
- Logos are stored inside the database as small images (resized to 96 by 96 pixels, with a size cap).
- A finished league locks all organizer actions and picks until it is reopened.

## Updating the site

1. Replace `index.html` in the repository with the new version (**Add file > Upload files** overwrites a file with the same name).
2. If the update includes SQL, run it in a **new query** in the Supabase SQL Editor first. Do not paste old and new blocks together.
3. Wait a minute for GitHub Pages and hard-refresh (or use a private tab) to avoid a cached copy.
4. If the update changes Pokémon data loading, rerun the relevant admin button.

## Troubleshooting

| Problem | Likely cause |
| --- | --- |
| Blank page | The two Supabase placeholders in `index.html` were not replaced |
| "Stats aren't loaded yet" | Press **Load stats and abilities** on the admin page |
| No Pokémon in Manage | Press **Load Pokémon and types** on the admin page |
| Type icons appear as small colored circles with letters | The image files could not be loaded; the fallback is harmless |
| "Invalid organizer code" | The code is wrong or from a different league |
| Picks or changes refused with "This league is finished" | Reopen the league from Manage |
| Error text appears at the bottom of the screen | It comes from a database rule (for example a tier limit or budget). Read it; it explains the rule |

## Roadmap

- Consolidated `supabase/schema.sql` in this repository for fresh installs
- Auction drafts (single nomination and multi-lot)
- In-app council voting for point drafts, with averaging and rounding
- Discord login so coaches can rejoin without a code, and season history
- Matchup center (team vs team comparison) on the Team data tab
- Season pages: schedule, standings, and results

## Credits

- Pokémon data and sprites from [PokéAPI](https://pokeapi.co) and the [PokéAPI sprites repository](https://github.com/PokeAPI/sprites).
- Pokémon and Pokémon character names are trademarks of Nintendo, Creatures Inc., and GAME FREAK Inc. This is an unofficial fan project and is not affiliated with them.
