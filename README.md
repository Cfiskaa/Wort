# Wort

A brewing recipe designer and batch log. One HTML file, no build step, no framework —
which is what makes it cheap to ship as a web app, an Android app and a desktop app
from the same source.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole application — markup, styles and logic |
| `manifest.webmanifest` | Makes it installable ("Add to Home screen", "Install app") |
| `sw.js` | Service worker; caches the shell so it opens with no network |
| `icons/` | App icons, including a maskable one for Android |
| `capacitor.config.json` | Android wrapper config |
| `package.json` | Convenience scripts only — there are no runtime dependencies |

## Run it locally

Open `index.html` directly and it works, but the service worker and install prompt
need a real origin. So:

```bash
npm run serve        # http://localhost:8080
```

## Ship it as a website / PWA

Copy the folder to any static host over HTTPS — a subfolder of an existing site is fine.

```
https://yourdomain.com/wort/
```

On Android, Chrome offers **Install app**. On Windows, Chrome and Edge offer the same
from the address bar. Both give you a real window and launcher icon, and both run
offline after the first load.

This is the cheapest route and covers both platforms. Take the Capacitor and Tauri
steps below only if you want store distribution or native file access.

## Build the Android app

```bash
npm install
npx cap add android
npx cap sync
npx cap open android      # opens Android Studio; build or run from there
```

Requires Android Studio and a JDK. Capacitor wraps the same `index.html`, so any change
to the app is just `npx cap sync` away. Bump `version` in `package.json` and
`versionCode` in `android/app/build.gradle` before each release.

## Build the desktop app

Tauri produces a small native binary (a few MB, versus ~100 MB for Electron):

```bash
npm install
npx @tauri-apps/cli init    # frontendDist: ".", devUrl: "http://localhost:8080"
npx @tauri-apps/cli build
```

Requires Rust and, on Windows, the MSVC build tools and WebView2.

## Where the data lives

Right now: `localStorage`, on each device separately. The app also detects a
claude.ai host and syncs there if present, but that path does nothing in the
Capacitor or Tauri builds.

## Undo

Anything that can rewrite the library — restoring a backup either way, importing
BeerXML or session data, removing empty recipes, merging duplicates — takes a snapshot
first. Three are kept. The Sync tab offers **Put it back**, naming what it would undo
and when.

An undo is a change like any other: records it brings back have their tombstones
lifted, records it removes gain one, and tombstones already standing are kept rather
than reverted, so the other device is told what happened instead of quietly
disagreeing.

## How this is tested

Sync, restore and undo interact through deletion markers, and reasoning about them one
case at a time is how three bugs got shipped. There is now a fuzz harness: two
simulated devices and a shared file, running random sequences of add, edit, delete,
rename a base recipe, revise a base recipe, go offline, restore, replace, undo and
sync — 200 sequences of 45 operations. Every run asserts that the two devices end up
identical, names and recipe history included, that every batch carries its base
recipe's current name, and that nothing deleted comes back unless a restore, an undo
or a later edit deliberately re-asserted it.

That harness found five real faults the hand-written tests had not: deletions tracked
against the last sync rather than the last save, timestamps bumped on records that had
not changed, undo adopting an old tombstone set wholesale, and — in 3.18.0 — two ways a
batch deleted on one device could come back: a batch following a rename counted as a
fresh edit, and a sync that renamed batches re-timed every record it had just received.

## Sync (OneDrive)

The Sync tab connects the app to a single JSON file in **OneDrive → Apps → Wort**,
using the authorisation code flow with PKCE and the `Files.ReadWrite.AppFolder` scope —
no client secret, and no access to anything the app did not create. Setup is one Azure
app registration; the steps are printed on the Sync screen with your own redirect URI
already filled in.

It syncs on launch, whenever the app regains focus, when the network comes back, and a
few seconds after any edit. Writes while offline stay local and go up on reconnection.

**How merging works.** OneDrive stores a file, not a database, so the merge is the
app's job. Every record carries the time it last changed; a deletion leaves a dated
tombstone. Merging takes the newer of each pair by id and honours a tombstone newer
than the record it refers to. Two devices can both work offline and neither loses a
record the other added, and a device that has been asleep for a month cannot resurrect
something deleted since.

Merging is three-way and field by field. Alongside the local copy and the one in the
file, the app keeps the copy as it stood at the last successful sync — the common
ancestor. That is what lets it tell "I changed this" apart from "they did".

Where only one side moved away from the ancestor, that side wins. Where both moved,
objects merge key by key and lists of identified rows merge row by row. So two devices
can work on the **same batch** at once: pre-boil figures typed on the laptop, gravity
readings logged on the phone, a hop weight changed on one and a hop added on the other
— all of it survives.

The only thing that cannot be merged honestly is the same field given two different
values. There the later save wins, because nothing else is defensible.

---

**The older note below is superseded by the section above.**

**Getting one database across PC and Android is the next piece of work.** The seam
is already in place — `save()`, `loadLocal()` and `connect()` in `index.html` are the
only functions that touch storage, so a sync backend slots in behind them without
touching the rest of the app.

The plan, when you're ready:

1. Move reads and writes to IndexedDB, keeping every record stamped with
   `updatedAt` and a `deleted` flag (tombstones, so a delete on one device
   propagates instead of being resurrected by the other).
2. Stand up Supabase or Firebase. Supabase is a plain Postgres with row-level
   security, which suits a records-and-relations app like this better.
3. Push and pull changed records on app open, on focus, and after each write,
   resolving by last-write-wins per record.
4. Keep every write local-first. Brew day happens in a garage with bad signal,
   and the app has to work there.

Until then, BeerXML export and import moves a library between devices by hand.

## Base recipes vs batches

Two separate collections, on purpose.

**Base recipes** are the reference library. Lock one and it goes read-only — the
fields grey out and nothing you do on a brew day can drift it. Unlocking is one
button, so it's a guard rail, not a cage. Imports from the Base recipes tab arrive
locked.

**Batches** are what actually happened. Brewing a base recipe deep-copies it into the
batch, with fresh row ids, so the two can never share an object. From then on you
change the batch freely: the grain you actually had, the mash temperature you actually
hit, the hop substitution you made at 15 minutes. The base stays as written.

A batch can be promoted back with *Save as base recipe*, which adds it to the library
locked — the way a recipe earns its place after it turns out well. *Reset to base*
goes the other way, replacing the batch's recipe while keeping the measurements and
the fermentation log.

Both sections import and export BeerXML independently.

## Comparing batches

Press **Compare** on the Batches screen and the cards grow checkboxes. Tick two or
more, press **Compare**, and they are laid out side by side — up to six, which is as
many columns as stay readable.

Any two batches can be compared. They do not have to share a base recipe: a Blonde
against an IPA tells you nothing about the beer but plenty about the brew day, and the
app does not get in the way. Parts of a split are listed here too, so you can hold two
halves of one wort against each other.

Columns run **oldest first**, and the earliest brew day is the one everything else is
measured against — the order a beer actually changed in. Each later column carries the
difference from it underneath the figure: *1.048*, and below it *−4 pts*.

Four things are shown.

**The table.** Three groups: what each batch's own recipe predicts, what was measured,
and the brew day itself — mash temperatures, pre-boil and post-boil volumes, pH, pitch
temperature. Measured gravities are the temperature-corrected ones, so a sample taken
at 120 °F compares honestly against one taken at 60 °F. A row nothing was measured for
in any column is left out rather than drawn empty. Past two batches the table scrolls
sideways and the labels stay put on the left. Tap a column head to open that batch.

**The fermentation curves,** laid over each other. The x axis is days from each
batch's own first reading rather than a calendar, since the brew days can be years
apart — the point is which one finished faster, not which one happened first. A batch
with fewer than two readings sits out of the chart but stays in the table.

**What stands out.** A few plain sentences about what the numbers do when set beside
each other: that mash in ran from 149 to 154 °F while final gravity ran 1.009 to 1.014,
and that the coolest mash is the one that finished driest. It will not tell you the
mash caused it. Two figures moving together is worth noticing and the inference is
yours; the app is not in a position to know whether it was the mash, the yeast or the
week the fermenter spent in a warm garage.

**Recipe differences,** in the same plain lines the revision history uses — *Centennial:
1 oz → 1.6 oz*, *Added fermentable: Crystal 40 0.5 lb* — each batch against the
earliest.

Nothing about a comparison is saved. It is built from the selection each time, writes
nothing and syncs nothing; leaving the screen or changing tab clears it.

## Recipe ID and renaming

Every base recipe has a **Recipe ID**, set when the recipe is created and never
changed afterwards — not by a rename, an edit, a sync or a restore. It is shown under
the recipe's name on the overview and in the editor, and typing the first few
characters of it into the library search finds that recipe. Batches point at their
base by this ID, never by name.

**Rename a base recipe and the batches brewed from it follow** when you press Save:
`160528 - Centennial Blonde` becomes `160528 - Centennial Blonde Ale`, the date and
anything else in the batch name left as it was. Split parts follow too
(`… — Part A`). The Save message says how many batches moved.

- A batch you named by hand — one whose name never contained the base name — keeps
  its name. It still shows the new base name in its *from …* line.
- A rename made on the other device reaches these batches in the same sync.
- Nothing follows while you are still typing; a sync that fires mid-edit leaves the
  batches alone until you save. A rename left unsaved is caught up on the next launch.
- Every **earlier name** is kept with the date it stopped being used (see *History*
  below), and the library search finds a recipe by any of them.

Former names are also what lets a backup made **before** a rename line up with the
recipe it came from, rather than landing beside it as a duplicate. Restoring a backup
still lays its values over what is here, so an old backup brings the old name back
with it; the ID and every batch's link to the recipe are unaffected, and the batches
follow that name too.

## History: revisions and earlier names

Every base recipe has a **History** section on its overview.

**Revisions.** When a base recipe is changed in a way that changes the beer — an
ingredient added or removed, an amount, alpha acid, a hop time or use, the yeast, the
equipment, the mash, the style, the method or the carbonation — and you save it, the
new state is recorded as the next revision. The first time, the recipe as it was before
becomes **Revision 1**, so there is always something to compare against. Renaming,
editing notes or the brewer, and locking are not revisions.

Leaving the recipe without pressing Save — switching tabs, closing the app — still
records the revision, because the edits had already landed. A change made but not yet
saved shows at the top of the list as *Changed since revision N*.

Each revision shows its date, what the recipe was called then, and a one-line summary of
the figures that moved:

> **Revision 3** · Dec 1, 2026
> OG 1.044 → 1.046 · IBU 51.67 → 50.80 · SRM 5.65 → 7.32

**What changed** opens the full list, in plain lines:

- Added fermentable: Crystal 40 0.5 lb
- Centennial: 0.62 oz → 1.12 oz
- Mash In: 154 °F → 150 °F

**Copy to a new base recipe** takes any revision, old or current, and makes it a recipe
of its own — new Recipe ID, unlocked, named *Kona Pale Ale Clone 5G (revision 1)*, with
a line saying where it came from. The original and its history are not touched.

**Earlier names** lists every name the recipe has had, newest first, with the date each
one was replaced. Names carried over from 3.18.0 show *date not recorded*.

History is only ever added to. Both devices' revisions survive a sync, even when both
changed the recipe offline, and restoring an older backup cannot remove revisions or
names recorded since — if the backup changes the recipe, that change is itself recorded
as a revision.

## BeerXML

BeerSmith's Session Data dialog is only partly exportable. These come across: measured
OG and FG, measured ABV, its own efficiency figure, brewhouse efficiency, batch and
boil size, the fermentation schedule, carbonation and what it was primed with, and the
mash tun's temperature, weight and specific heat.

These have no BeerXML tag and live only in BeerSmith's own `.bsmx`: measured batch
size, measured pre-boil volume and gravity, post-mash gravity, end-of-runnings gravity,
mash pH, sparge runoff pH. **Session data (.bsmx)** on the Batches screen reads them.

It matches on the batch name, ignoring case and punctuation, and fills only blanks —
anything already recorded is left alone. Volumes in that file are fluid ounces, and
every figure carries a `_SET` flag: zero means BeerSmith is showing its own estimate
rather than a measurement, and those are skipped. It reads session figures only; the
recipe itself still comes from BeerXML.

Importing into **Batches** also reads what BeerSmith recorded about the brew itself:
measured OG and FG, its own efficiency figure, the fermentation schedule (primary and
secondary days and temperatures, conditioning time), and tasting notes. Status is set
from the data — a batch with a final gravity comes in Packaged — and the packaging
date is worked out from the brew date plus the fermentation days.

Two corrections are applied on the way in. BeerSmith carries DATE over from whatever
recipe a brew was cloned from, so where a batch name starts with a date (`170624 - …`)
that date wins. And equipment items such as an immersion chiller, which BeerSmith
stores with a placeholder weight, are recorded as one item rather than "2.06 tsp".

Import from the **Base recipes** tab to stock the library; import from the
**Batches** tab to log beers brewed elsewhere.

**Import** reads BeerXML 1.0 — what BeerSmith, Brewer's Friend, Brewfather and
BeerTools all export. It reads the recipe, fermentables, hops, yeast, equipment and
mash steps, and converts from BeerXML's metric units.

BeerSmith template entries, which carry unfilled placeholders like `$name` and
`$notes`, are skipped rather than imported as empty recipes, and the import message
says how many were left out. If some already slipped into the library, the Base recipes
screen offers to remove any recipe with no ingredients and no notes.

Two things to know:

- `.bsmx` is BeerSmith's own format, not BeerXML, and is not supported. In BeerSmith,
  select recipes and choose **File → Export → BeerXML**.
- Miscellaneous ingredients and water profiles land in the recipe notes rather than
  as structured data, because the app does not model them yet.

**Export** writes a BeerXML file that BeerSmith and the others will read back.

## Brew-day timer

Open a base recipe or a batch and press **Brew day**. The timer builds itself from
that recipe: one phase per mash step at its own target temperature, then the boil,
then any whirlpool stand.

Every hop and every misc item with a Boil or Whirlpool time becomes a trigger. The
boil phase lists them counting down, highlights each one as it comes due, beeps
twice, and lets you tick it off. Elapsed time is measured from wall-clock stamps and
saved to the device, so locking the phone, switching apps or reloading the page does
not drift the countdown, and the timer is still there when you come back.

Pressing Start also requests a screen wake lock where the browser supports it.

## Profiles

Equipment and mash profiles are fully editable on the Profiles tab. Each one collapses
to a summary line and opens to its whole field set — for equipment that is batch size,
boil time, efficiency, boil-off, trub and chiller loss, lauter deadspace, grain and hop
absorption, hop utilisation and tun capacity; for a mash it is grain temperature,
thickness, infusion and sparge temperatures, and an editable step list.

Both can be duplicated, which is the quick way to make a variant without retyping.
Editing a profile never reaches back into recipes already built on it — a recipe keeps
its own copy from the moment you load one in.

## Reading a recipe, then editing it

A recipe opens as something to read: name and style, the colour bar, the five style
gauges, the key figures, then the grain bill with proportion bars, the hop schedule
with per-addition IBU, the misc list, the mash steps with their infusion volumes, the
stock check, and every batch brewed from it. No input boxes anywhere.

A bar pinned to the bottom carries **Brew day** and **Edit**. Edit opens the form you
already know; its back button returns to the overview rather than to the library. New
and duplicated recipes open straight into edit, since there is nothing to read yet.

## Hot liquor tank plan

Under the mash schedule, on the recipe overview, and as a look-ahead on each brew-day
timer step: every draw of hot water in the order you need it, with its own
temperature.

| Heat | gal | °F |
|---|---|---|
| 1. Strike — Mash In | 3.92 | 170.9 |
| 2. Mash Out | 1.02 | 212 |
| 3. Sparge | 4.21 | 168 |
| Total into the HLT | 9.14 | |

Steps that raise temperature by direct heat or decoction add nothing, since no water
goes in. The total always matches Total water in the figures below it.

## Appearance

Dark by default, matching the instrument palette the mockups were drawn in:
background `#0E1419`, surface `#16202A`, text `#E3EBEF`, accent `#56C4D8`. The only
warm colour anywhere is the beer itself, computed from SRM.

The drawer offers **Dark**, **Light** and **Match system**. Earlier builds followed the
system setting with no way to override it, which meant a light desktop rendered a
completely different-looking app.

## The batch screen

A batch has four sections: **Batch**, **Brew session**, **Fermentation**, **Notes**.
The batch name sits above them, so it is on screen whichever one you are in, and on a
narrow screen the top bar names the section you are looking at — the strip itself can
scroll the active tab out of sight.

**Batch** holds the **Bill**: fermentables, hops, miscellaneous and yeast in one list,
in the order they go in. Collapsed, each ingredient is one line of plain text, as few words as it can carry —
*2-Row · 9 lb · 90%*, *Magnum · 0.5 oz · 60m · 26 IBU*, *Citra · 2 oz · WP 20m*,
*Irish Moss · 5 g · boil 15m*, *US-05 · 81% att*. No input boxes at all, so the list
stays short and a stray touch cannot change a weight. Tap the line and it opens in
place with every field, the name, and the button to remove it. The mash schedule is
named in the heading above, beside the date and status.

Numbers are shown to two decimal places throughout. A specific gravity is the one
exception and keeps its third, since 1.05 and 1.052 are different beers.

## Saving

A recipe or batch tracks what it looked like when you opened it. Edits still land
immediately, so nothing is lost to a closed tab, but a **Save** button appears as soon
as anything differs and leaving asks: Cancel, Discard, or Save. Discarding puts back
the copy you arrived with. **Mash** and
**Equipment** have moved off this tab, to their own tab and to Brew session.

Dragging a target counts as an edit like any other, so Save appears and leaving asks.
It did not until 3.24.0 — an adjustment landed with no way to keep or drop it.

Each row also has a library button. It opens a searchable list rather than a datalist,
because the arrow a datalist draws on Android opens nothing when tapped. Choosing from
it fills in the figures: alpha acid for a hop, PPG and colour for a malt, the whole
set for a misc item. Target gravity is shown read-only, since it comes
from the recipe; measured OG and FG are shown here but edited in Brew session.

**Brew session** opens with the log box, so a note takes one tap on a phone. Every
entry is stamped and also appended to **Notes**, which is where you will read them back.

## Batch sparge and the hot liquor tank

**Batch sparge** is a mash step type. Its volume is not something you enter — it is
whatever the boil still needs after the first runnings, so it fills itself in and
appears in the step row, the water plan and the brew-day timer.

The mash carries a **mash tun temperature** beside the grain temperature, and the
equipment profile a **mash tun heat capacity** in quarts of water equivalent. A cold tun
takes heat out of the strike water like the grain does: with 4 qt of capacity, a 50 °F
tun pushes the strike from 165 to 193 °F, and a preheated one changes nothing. Leave the
capacity at zero and the tun is ignored entirely.

Equipment profiles carry an **HLT to mash tun loss**. Water cools on the way across, by
roughly 10–15 °F depending on the season and whether the tun was preheated. With it set,
the water plan gains a **Heat HLT to** column: the mash wants 166, so the tank goes to
178.

## Sections

A recipe and a batch are each split into tabs rather than one long scroll. A recipe
has Equipment, Fermentables, Hops, Yeast, Misc, Mash and Notes; a batch puts Batch,
Brew session and Fermentation in front of the same seven. The strip scrolls sideways
on a narrow screen, and the stats readout stays visible throughout.

Below 620px the ingredient tables stop being tables. Each row becomes a small card with
the name on its own full-width line and the numbers beneath it, each labelled with the
column heading it lost — so an ingredient name is readable instead of squeezed into a
column alongside six numeric fields.

## Designing by target

The sliders live on the readout, not on the ingredients. They are **locked until you
press Adjust targets**, so a recipe cannot be nudged by a stray touch. Then drag
**Original gravity**, **Alcohol** or **Bitterness** and the grain and hops move to meet
it — you set what you want the beer to be and the quantities follow.

Moving gravity moves bitterness, and that is left alone rather than corrected away: a
denser wort draws less from the same hops, so the same additions give fewer IBU. The
gauge says so while the targets are unlocked. Drag bitterness back afterwards and the
hop weights are rescaled.

The number worth watching while you do it is the **bitterness ratio** below the gauges.
Raising gravity from 1.048 to 1.070 with the hops untouched takes IBU from 41 to 34 —
but BU:GU from 0.84 to 0.48, which is the balance actually shifting.

Colour is not draggable. On a batch, the target gravity tracks whatever the recipe now
predicts.

### Changing your mind

Beside **Done adjusting** there is **Revert adjustment**, which puts the grain and hop
weights back to what they were when you pressed Adjust targets — and nothing else. A
hop weight you typed in before unlocking the targets is yours and is left alone; so is
anything else you changed meanwhile. On a batch the target gravity follows back down
with it.

That is narrower than **Discard**, which rewinds the whole recipe or batch to how it
stood when you opened it. So there are three ways out of an adjustment: keep it (Done
adjusting, then Save), undo just it (Revert adjustment), or undo the whole visit
(Discard on the way out).

Each solve is exact rather than searched. Gravity is linear in grain weight, bitterness
is linear in hop weight at a fixed boil gravity, and colour inverts the Morey curve.

| Target | What moves |
|---|---|
| Original gravity | The grain bill |
| Alcohol | The grain bill, via the gravity the yeast's attenuation implies |
| Bitterness | Hops that actually contribute IBU — dry hops are left alone |

Two modes decide how the gravity and bitterness solves distribute:

- **Scale the bill** — everything moves in proportion, percentages preserved
- **Base malt only** — one ingredient absorbs the whole change and the specialty grains stay put

Final gravity has no slider: it follows from the gravity and the yeast's attenuation,
so change the yeast rather than the number.

Changing section keeps your place on the page — it is not a new screen, so the view
stays where you were reading. Moving between screens does return to the top, but eases
there rather than jumping, and respects a reduced-motion preference.

## Swiping

On a touch screen, flicking left or right moves one section along — recipe editor,
batch, or recipe overview. The gesture is ignored when it starts on a control, a
scrolling table, a chart or a tab strip, and when it is more vertical than horizontal.

## Navigation

On a narrow screen the tab row collapses into a hamburger at the top left. The drawer
is available from every screen, the brew-day timer included, and lists each section
with its item count, the running timer with its live countdown, and the unit toggle.
Above 760px the tabs come back and the hamburger disappears.

## Inventory and the ingredient library

Inventory name fields draw on the same databases as recipes — the right one for each
category — so picking a name brings its unit with it and the row shows its figures:
alpha acid for hops, PPG and colour for fermentables, lab and attenuation for yeast.

The stock check on a recipe matches by meaning rather than by string. Library names
carry maltster and region, people stock plain names, and these all resolve:

| In the recipe | In your stock |
|---|---|
| Pale Malt: Brewers Malt, 2-row (Briess) | 2-row |
| Caramel Malt: Caramel Malt 60L (Briess) | Crystal 60 |
| Hallertauer Mittelfrüh (German) | hallertau |
| SafAle US-05 | US-05 |

Matching is scoped to the ingredient's own category, so a Crystal hop never satisfies
a crystal malt. Anything short gets a **+** to add it to stock at the quantity you're
missing; **Add all** does the lot; **Shopping list** writes a plain text file grouped
by category.

## Taking a batch out of stock

**Take from stock** on a batch subtracts everything the recipe calls for from
Inventory, and records exactly what came off. **Return to stock** puts it back on the
number it started from.

Weights convert, so half a pound comes off a row kept in kilograms correctly; a packet
of yeast only matches a packet. Where stock is short it takes what is there rather than
driving the shelf negative, and says how many were short. Anything not in stock at all
is skipped and counted.

## Brew session

Every batch has a **Brew session** panel for what actually happened, as against what
the recipe predicted: strike temperature, mash in and out, first runnings, pre-boil
volume and gravity, post-boil volume, volume transferred, pitch temperature, and a
timestamped log you can add to from the batch screen or from the timer itself.

Gravity samples take a temperature beside them and are corrected before anything is
derived from them, against whatever your hydrometer is calibrated at. A reading of
1.044 taken at 120 °F is really 1.055 — about eleven points, which is the difference
between a beer that hit its numbers and one that did not.

From those it derives three efficiencies, which are three different things:

| | Measured at | What it tells you |
|---|---|---|
| Mash | pre-boil gravity × pre-boil volume | how well the grain converted and rinsed |
| Kettle | OG × post-boil volume | how much made it through the boil |
| Brewhouse | OG × volume into the fermenter | what you actually got to ferment — **the figure the recipe model uses** |

The gap between mash and kettle is boil-off measurement error. The gap between kettle
and brewhouse is everything you left behind in the kettle.

**Update equipment from these** writes the measured brewhouse efficiency and actual
boil-off rate back into the batch's equipment, so the next recipe built on that
profile starts from reality rather than a guess.

## What the efficiency number means

The **efficiency** on an equipment profile is **brewhouse efficiency**: the share of
your grain's sugar that reaches the fermenter. It is the same thing BeerSmith calls
*BH Efficiency*, so a profile carried over from there means what it always meant, and a
recipe predicts the same original gravity in both programs.

Everything the beer loses on the way — what the mash leaves behind, what stays in the
kettle as trub, what the chiller holds — is already inside that one number. So a
recipe's predicted OG is simply the grain's potential, times the efficiency, over the
batch size.

Pre-boil gravity is worked out from the same sugar at the larger kettle volume, because
the wort you later leave behind in the trub is still in the kettle when you take that
reading. Gravity at the end of the boil and gravity into the fermenter are the same
number; only the volume differs.

After a brew, **Brew session** shows the efficiency you actually hit at all three
points, with your profile's figure printed beside the brewhouse one so you can see how
the forecast compared.

## Splitting a batch

One wort, two fermenters, different dry hops. **Split batch** on any batch asks for
two to four parts and their shares, then creates them as separate batches.

Each part gets a deep copy of the recipe with every quantity scaled by its share —
grain, hops, misc, and all the volumes. Because the sugar and the volume scale
together, **OG, FG, ABV, IBU, colour and BU:GU come out identical in every part and
identical to the parent**; only the batch size differs. A 60/40 split of a 5 gallon
batch gives 3 and 2 gallons at the same 1.064 and the same 65 IBU.

Each part carries forward the brew date, the measured OG and the whole brew session,
since all of that happened before the split. Each gets its own empty fermentation log.
From that point they are independent: change the dry hop on one, the yeast on the
other, add a secondary addition to just one of them.

The parent is marked **Split**. Parts do not appear as cards of their own on the batch
list — a split was one brew day, not three. Open the parent and they are tabs across
the top: **Whole batch**, then each part. The parent holds everything up to pitching;
the parts hold the dry hops, readings and final gravity.

Searching is the exception: a query that matches a part shows it, since hiding a
search result would be unhelpful. Compare is the other exception — parts are listed
there so two halves of one wort can be held against each other. A split also counts
once in a recipe's brew history.

## Miscellaneous ingredients

Water salts, finings, spices, lactose, and kit like an immersion chiller sit in their
own section with an amount, unit, use stage and time. Anything scheduled at Boil or
Whirlpool joins the timer automatically — which is how "sanitise the chiller with 15
minutes left" becomes something that beeps at you.

They round-trip through BeerXML. Since BeerXML has no unit for "1 tablet" or "1 tsp",
the real unit travels in DISPLAY_AMOUNT, which BeerSmith also reads.

## The arithmetic

| Quantity | Method |
|---|---|
| Gravity | Points per pound per gallon, efficiency applied to mashed grain only |
| Bitterness | Tinseth, referenced to post-boil volume, with form adjustments (pellet +10%, plug +5%, leaf none; first wort +10%) and an equipment-level utilisation factor |
| Hop stand | Half the stand time inside the Tinseth exponential |
| Diastatic power | °Lintner weighted across the grain bill; under 30 is flagged |
| Colour | Morey |
| Strike and step infusions | Standard 0.2 grain-to-water specific heat ratio |
| Attenuation | Apparent, from the first yeast listed |

Decoction pull volumes remain an approximation. Everything else was checked line by
line against the Brewing Recipe Template v5.0.6 workbook and agrees to within 0.05%
on its own worked example — pre-boil gravity, OG, MCU, SRM, Tinseth utilisation at
60 and 10 minutes, and total IBU.

The ingredient, yeast and style databases come from that workbook: 246 fermentables
with diastatic power, 148 hops with substitutions and flavour notes, 313 yeasts with
lab, flocculation and temperature range, and all 125 BJCP 2021 styles.

## Licence

Yours. Do what you like with it.
