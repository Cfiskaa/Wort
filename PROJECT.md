# Wort — project handover

A homebrew recipe designer and batch log. One self-contained HTML file, no build step,
no framework. Written for Chris, who has been brewing since 2016 and arrived with
eight years of BeerSmith history to carry across.

Current version **3.24.0**. The live copy is published at
<https://claude.ai/artifact/2XkaoEq9yjhR3J32oTYcmu> and is also hosted from GitHub
Pages as an installable PWA.

---

## What is in this bundle

| | |
|---|---|
| `index.html` | the whole application, about 332 KB |
| `sw.js` | service worker — network-first for the page, cache-first for assets |
| `manifest.webmanifest`, `icons/` | PWA install metadata |
| `README.md` | feature-level documentation, kept current |
| `tests/` | 28 suites plus a fuzz harness, and `run.sh` |
| `package.json`, `capacitor.config.json` | packaging for the native routes |

To run the tests: `cd tests && npm install jsdom && sh run.sh`. They drive the real
application in jsdom; there is no mocking of the app itself.

### How the files sit in this claude.ai project

Project uploads cannot hold folders, so the layout is kept by path names:

| In the project | Real path in the repo |
|---|---|
| `wort-index.html` | `index.html` |
| `sw.js`, `manifest.webmanifest`, `package.json`, `README.md`, `PROJECT.md` | same name, repo root |
| `/capacitor.config.json` | `capacitor.config.json` (repo root) |
| `tests/*.js`, `tests/run.sh` | `tests/` — saved individually |
| `wort-tests.js` | older single-file copy of the tests; `tests/` is the current set |
| `wort-clean.json` | `source-data/wort-clean.json` |
| *(not in the project)* | `icons/*.png` and `source-data/brews.bsmx`, `brews_1.xml` |

The icons are PNGs and the project only holds text written from a session, and the two
BeerSmith files (~2.6 MB) would exceed the project's 2 MB knowledge limit. All of it is in
`wort-project.zip` in Chris's `Downloads\Wort` folder on his PC, the full bundle.

**Test fixtures.** Since 3.18.0, `clean_test`, `twice` and `undo_test` read
`../source-data/wort-clean.json` relative to `__dirname` and run anywhere. Three still
read fixed paths from an old work session and need `brews_1.xml`, which is not in the
project: `j_test` (in `run.sh`), `nav_test`, `frozen_test`. Point them at
`../source-data/` the same way before trusting a clean run of those.

---

## How it is built

**One file.** `index.html` holds the styles, the markup shell and all the JavaScript.
State lives in a single object `S`; `render()` rebuilds the screen from it; events are
delegated from `#app`. There is no component framework and no bundler.

**Editing by text patch.** Because it is one large file, changes have been made by
locating an exact string and replacing it. **This has gone wrong three times** — a
replacement span ran past its intended end and silently deleted `recipeOverview`,
`profilesView`, `shortfall` and `equipPanel`. If this keeps happening the file should
be split into modules. Until then, after any structural edit, run:

```
node -e "const h=require('fs').readFileSync('index.html','utf8');
  const want=['billTable','recipeOverview','profilesView','equipPanel','shortfall','solveOG','followBaseNames','alignIds','historyPanel','recordRevision','diffRecipes','copyRevision','batchList','sessionCalc','drawFermChart','compareView','compareRows','compareNotes','drawCompareChart','cmpList','cmpLabel','cmpSpan','markDirty','markDirtyFast','solveGuard','revertSolve'];
  console.log(want.filter(f=>!new RegExp('function '+f+'\\\\b').test(h)))"
```

**Patch scripts must write only if every replacement matched.** A script that reports
four successes then misses the fifth has written nothing — that has also cost a round.
The 3.20.0 patch script took this further and is worth copying: each replacement asserts
it matched **exactly once**, the count is checked for all of them, and the file is
written only at the end. It caught a stray `$` doubling on the first run, before any
bytes reached `index.html`.

---

## Release checklist

Every release, in this order:

1. **Bump the version in all three places, to the same string:**
   - `APP_VERSION` in `index.html` — shown in the drawer under VERSION
   - `CACHE` in `sw.js` (`"wort-vX.Y.Z"`) — **never skip this.** The browser only
     installs a new service worker when the bytes of `sw.js` change, and only the
     activate step clears old caches. The page itself is network-first so it would
     update anyway, but the manifest and icons are cache-first and would stay stale,
     and installed copies would keep piling up old caches.
   - `version` in `package.json` — this one has been missed: at 3.22.0 it was still
     reading 3.20.0, two releases behind. Check it rather than assuming.
   - For an Android build, also `versionCode` in `android/app/build.gradle`
2. Run the missing-function check above, then the full suite (`sh run.sh`). Run the
   fuzz harness if anything touched sync, restore, undo, tombstones or base recipe
   names.
3. Update `README.md` for any feature change, and this file's version line and Open
   threads.
4. Publish: republish the claude.ai artifact and push to GitHub Pages.
5. **Save the changed files back into the claude.ai project "Wort"** so the next
   session starts from this version. Project knowledge does not update itself when the
   artifact is republished or the repo is pushed. Do this once per release, not per
   edit. Project file names: `wort-index.html` is `index.html`; `wort-tests.js` holds
   the tests.

---

## The data model

- **Base recipes** are a locked reference library — the beer, not the brew day.
- **A base recipe's `id` is its permanent identity** (shown as *Recipe ID*). It is set
  at creation and nothing rewrites it: not a rename, not sync, not a restore. Batches
  link by `baseRecipeId`. The name is just a field.
- **Name history** is `names`: rows `{id, name, until}`, never trimmed, written by
  `noteFormerName` when a saved (or abandoned-with-edits) recipe changed its name.
  3.18.0 kept a plain `aka` list; `migrate()` turns it into rows with ids
  `aka-<i>-<name>` (deterministic, so two devices migrating agree) and `until: 0`.
- **Revisions** are `revs`: rows `{id, at, name, recipe, first?}` where `recipe` is the
  whole content at that moment. A revision is recorded when the *material* content
  differs from the latest one — `materialOf()` drops name, notes, brewer, lock, ids and
  history, rounds numbers to three places and runs both sides through `migrate()` so a
  default added by a later version never reads as an edit. Numbering is by `at` when
  shown, never stored. Revision 1 is laid down by `markDirty` (or `markDirtyFast`, on a
  dragged target) the moment a recipe with no history first differs
  (`baselineRevision`), so a closed app cannot lose the starting point. The current
  state becomes a revision on Save, on leaving the recipe any other way (`beginEdit` →
  `closeRecipeEdit`), at boot, and after a restore. Restores join `revs` and `names` by
  row id instead of letting the backup's list replace them. Sizes: about 2–4 KB per
  revision.
- **Copy a revision** (`copyRevision`) makes an unlocked base recipe from a revision's
  content via `snapshot()`, with `copiedFrom {id, name, rev, n, at}` and no history.
- **Batches follow their base's name.** `baseRecipeName` on a batch is the base name it
  last followed. `followBaseNames()` compares it with the base's current name and, where
  they differ, swaps the **last** occurrence of the old name in `batch.name` and
  `batch.recipe.name` (so a `160514 - ` date prefix is never hit), then updates
  `baseRecipeName`. A batch whose name never held the base name was hand-named and
  keeps it. It runs on Save of a base recipe, inside `doSync` after the merge and
  before the upload, at the end of `restoreDoc`, and at boot. It skips a base that is
  open and dirty on this device, so a sync mid-typing never writes a half-name.
  **It never moves a batch's `_u`:** it writes the followed batch into `SEEN` so
  `stamp()` treats it as unchanged, and `doSync` does not stamp after the merge. See
  bugs 7 and 8.
- **Batches** each carry their own deep copy of a recipe, plus measurements, a brew
  session, readings, and optional split lineage. Editing a batch never touches its base.
- **Equipment and mash profiles** are loaded into a recipe by value, not referenced.
- **Inventory** is matched to ingredients by a fuzzy name matcher, not by id.

Every record carries `_u`, the time its content last changed. Deletions leave a dated
tombstone. This is what makes sync work; see below.

## Unsaved changes, and adjusting targets (3.24.0)

Two snapshots, at two scales. Keep them distinct.

**`EDIT_SNAP`** is the record as it stood when it was opened, taken by `beginEdit()`.
Edits land in `S` and in storage immediately — nothing is lost to a closed tab — so what
Save and Discard decide is only whether you keep the state you arrived with.
`markDirty()` compares the live record against that snapshot, which means parsing it,
and it is called from the `input` listener for typed fields.

**`SOLVE_SNAP`** is narrower: the fermentable and hop weights as they stood when
**Adjust targets** was pressed. `solveGuard()`, called at the top of `refreshStats()`,
takes it whenever the sliders are live and the snapshot does not already belong to the
record on screen, and drops it when they lock. `revertSolve()` restores those weights by
row id, re-runs `syncTarget()` and leaves everything else alone — a hop weight typed in
before unlocking is the person's, not the solver's. The alternative, reusing
`EDIT_SNAP`, would throw that away too.

Two details worth keeping:

- A dragged slider fires `input` on every frame, so the solve branch calls
  **`markDirtyFast()`**, which sets the flag outright instead of parsing the whole
  record 60 times a second. The precise `markDirty()` runs on `change`, once, at the end
  of the drag, and clears the flag again if the slider came back to where it started.
  Same reason `patchStats()` exists rather than `refreshStats()` on every frame.
- Until 3.24.0 `data-solve` was simply absent from the `input` listener's dirty gate, so
  dragging a target wrote to storage and showed no Save button, and leaving did not ask.
  There was no way to keep or drop an adjustment. **The dirty gate is an allow-list of
  `data-` attributes; anything new that mutates a record has to be added to it.**

## Comparing batches (3.20.0)

Entirely read-only. It adds no records, writes no `_u`, leaves no tombstones and touches
nothing in sync, restore or undo — which is why the fuzz harness was not in play for it.
Its three state keys (`compare`, `cmpMode`, `cmpSel`) are deliberately **not** in `KEYS`,
so `save()` never persists them and they never reach the sync document. Changing tab
clears them.

- `cmpList()` resolves `S.cmpSel` to batches and **sorts by brew date ascending**. The
  first column is therefore the earliest brew day, and it is the reference every other
  column's delta and recipe diff is taken against. That is the order a beer changed in.
- `compareRows(list)` takes an **array**, not a pair. Each row is
  `{label, vals[], fmt, dfmt}`. `fmt` renders a value; `dfmt` renders the difference
  from column one. They are separate on purpose: **a temperature difference is a span,
  so it carries no 32 degree offset** — `tOut()` would turn a 5 °F gap into −15 °C.
  Volumes and weights are pure scale factors and convert either way.
- Rows where nothing was measured in any column are dropped, so comparing two planned
  batches does not render fifteen empty lines.
- Values come from `calc()` (predicted) and `sessionCalc()` (measured). Gravities are
  the **corrected** ones `sessionCalc` already produces — two batches sampled at
  different temperatures would compare falsely on the raw figures.
- `diffRecipes()` is reused unchanged, run once per non-reference batch against the
  reference. That is N−1 blocks rather than the N·(N−1)/2 of every pair.
- `drawCompareChart()` plots gravity on **days from each batch's own first reading**,
  not a calendar, because the brew days can be years apart. A batch with fewer than two
  readings is left out of the chart but stays in the table.
- `compareNotes()` states what the numbers do and never why. Where two figures move
  together it says so and names the batches; it does not claim one caused the other.
  Thresholds are deliberately dull (2 °F on mash, 3 points on efficiency and
  attenuation, 5 °F on pitch) so it stays quiet on noise.
- The cap is `CMP_MAX = 6`. Above two columns the table scrolls sideways with the label
  column stuck to the left; six is where that stops being readable on a phone.

## The calculations

Verified line by line against Chris's own spreadsheet, agreeing to within 0.05%:

- Gravity by points-per-pound-per-gallon, efficiency applied to mashed grain only, and
  **referenced to the batch volume** — see *What efficiency means* below
- IBU by Tinseth, referenced to **post-boil** volume, whirlpool counted at half time
- Colour by Morey, `1.4922 × MCU^0.6859`
- Strike water from grain mass, tun mass and thickness; infusion volumes from the same
  heat balance; a batch sparge takes whatever the boil still needs
- FG from yeast attenuation alone — mash temperature is **not** modelled

**Targets drive the ingredients, not the reverse.** Dragging Original Gravity, Alcohol
or Bitterness solves for the grain or hop weights. Each solve is exact rather than
searched. Moving gravity moves bitterness and that is left alone deliberately: a denser
wort draws less from the same hops. An earlier version held bitterness constant; that
was wrong and was reverted.

Colour is not draggable. Targets are locked until **Adjust targets** is pressed, and
since 3.24.0 **Revert adjustment** sits beside **Done adjusting** while they are live.
A solve only ever writes `f.lb` and `h.oz` — that is what makes a narrow revert
possible, and anything that widens it has to widen `SOLVE_SNAP` with it.

## What efficiency means (changed in 3.22.0)

`effPct` on an equipment profile is **brewhouse efficiency**: the share of the grain's
potential sugar that reaches the fermenter. That is what BeerSmith's *BH Efficiency*
field means, and every efficiency figure in Chris's library was measured by BeerSmith on
that basis, so reading it any other way puts the whole library on the wrong footing.

Until 3.22.0 `calc()` read it as **kettle** efficiency and divided the sugar by the
post-boil volume (batch + trub/chiller loss). Both are internally consistent — the
difference is only which loss the percentage is taken before — but with a 1 gal trub
loss on a 5.25 gal batch it understated predicted OG by the ratio of those volumes, 19%.
Measured against 62 of Chris's brews it under-predicted on 46 of them, median 2.4 points
low. On the batch-volume basis the bias is gone: signed median −0.4 points, split 23/43.

In `calc()`:

```
pts        = potential x effPct          -- sugar reaching the fermenter
ptsKettle  = pts * post / batch          -- what the kettle held, before trub took its share
og         = 1 + pts/batch/1000          -- same gravity in the kettle and the fermenter
preG       = 1 + ptsKettle/pre/1000      -- the pre-boil reading is taken from the kettle
```

Trub and chiller loss carries wort away at the gravity it already has, so gravity at the
end of the boil and gravity into the fermenter are **the same number** — only the volume
differs. That is why `og` divides by `batch` and the pre-boil figure scales back up.

Three things must move together, and did:

- `solveOG` in "base malt only" mode inverts the same relationship, so its per-pound
  term divides by `c.batch`, not `c.post`. "Scale the bill" mode is proportional and
  basis-independent.
- The Brew session readout now prints *(recipe uses N%)* beside **brewhouse** efficiency
  rather than kettle, because brewhouse is the figure `effPct` now answers to.
- **Update equipment from these** writes `s2.bhEff` into `effPct`. Writing the kettle
  figure there — which is what it did — would put a number on the wrong basis straight
  into the forecast, which is the same class of mistake the change fixes.

`sessionCalc()` is untouched. All three measured efficiencies still mean exactly what
they meant, and the brewhouse one was separately verified against BeerSmith's own
recorded figure on 54 brews: mean difference 0.47 points. It also matches the method in
BeerSmith's own article, whose formula reduces to Wort's once the volume-normalised
potential is substituted.

Worked example, `240526 - EiPA V2`: 419.4 potential point-gallons, 82% on the grain is
343.9 reaching the fermenter, over a 5.25 gal batch gives **1.066**. BeerSmith's own
screen shows 1.065 and an *Est Mash Eff* of 97.6%, which is 82 x 6.25/5.25 — the
trub-volume ratio, confirming the two models differ only in where the percentage is
taken.

## Sync

OneDrive, through the Microsoft Graph app folder, using the authorisation code flow
with PKCE. No client secret. The app can see only the file it created. A personal
Microsoft account needs `consumers` as the tenant, not `common`.

OneDrive stores a file, not a database, so **merging is the app's job** and is
three-way: local, remote, and the copy as it stood at the last successful sync. Where
only one side moved from that ancestor, that side wins. Where both moved, objects merge
key by key and lists of identified rows merge row by row. Two devices can work on the
same batch at once.

### What has gone wrong here, and why it matters

Eight bugs shipped in this area. They are listed because they share a shape.

1. **Frozen snapshots.** Documents from the artifact database arrive frozen; the app
   mutated them. Every click failed silently. Fixed by deep-copying on read.
2. **Replace left no tombstones**, so the other device pushed the old records back.
3. **Replacing twice with the same file deleted everything** — the second replace
   tombstoned the ids the first created, and the file re-added those same ids. A
   restore now lifts any tombstone over a record it carries.
4. **Deletions were tracked against the last sync, not the last save.** A record added
   by a restore and deleted before syncing left no tombstone.
5. **Undo adopted the snapshot's tombstone set wholesale**, erasing deletions made
   since without bringing those records back.
6. **Lining up a backup's ids left references behind** (found and fixed in 3.18.0).
   `alignIds` re-pointed an incoming recipe at the local id with the same name, but the
   incoming batches still carried the backup's recipe id in `baseRecipeId`, so they
   arrived orphaned. It also could not match a recipe renamed since the backup was
   made. It now matches on current *or former* names, and moves `baseRecipeId`,
   `parentBatchId` and `splitInto` with any id it changes.
7. **A batch following a rename counted as an edit** (shipped in 3.18.0, fixed in
   3.19.0). Renaming a base re-stamped its batches; a batch the other device had
   deleted offline then looked edited after its deletion and came back.
8. **Stamping after a merge** (shipped in 3.18.0, fixed in 3.19.0). `doSync` called
   `stamp("batches")` after merging so the follow-renames would be recorded — which
   gave every record that had *just arrived* this moment's time, outranking the other
   device's tombstones. Rare: about 1 trial in 600. Never call `stamp` between
   `mergeDoc` and the upload.

The common thread is reasoning about one case at a time. **The fuzz harness exists
because of this.** `tests/fuzz.js` runs two simulated devices against a shared file
through random sequences of add, edit, delete, rename a base recipe, revise a base
recipe, go offline, restore, replace, undo and sync — 200 sequences of 45 operations —
asserting that the devices converge (ids, names, revision and name history), that every
linked batch carries its base's current name, and that nothing deleted returns unless
something deliberately re-asserted it. It found bugs 4, 5, 7 and 8, which the
hand-written tests had not. Bug 8 only showed beyond seed 200: before shipping a sync
change, also run seeds 201–800 (edit the `Array.from` line). With the sync-time
`followBaseNames` call removed it fails 53 of 200, so it does see that path. **Run it
before shipping anything that touches sync, restore, undo, tombstones or names.**

## Safety

Anything that can rewrite the library takes a snapshot first; three are kept, and the
Sync tab offers **Put it back**. Backups restore by **name**, not by id, because two
installations give the same brew different ids — that mistake produced duplicates.
For base recipes, former names count too. A backup is treated as an overlay: a field it
does not carry is no opinion, not a deletion — so a backup from before a rename brings
the old name back (the id and links hold, and the batches follow).

---

## Conventions to keep

- **Two decimal places everywhere.** Specific gravity is the single exception and keeps
  its third place, because 1.05 and 1.052 are different beers.
- **Mobile first.** The Bill is one line of plain text per ingredient, as few words as
  it can carry; nothing is a field until the row is opened. The comparison table is the
  one place a wide table survives, and only because the label column is sticky and the
  rest scrolls.
- **No `window.confirm`, `alert` or `prompt`.** A sandboxed iframe ignores them and
  returns false, which silently broke six destructive actions. Use `confirmBox`.
- **No `<datalist>` for ingredient fields.** Android draws the arrow and opens nothing.
  The Library picker replaces it.
- **Every control that changes a record must reach the dirty flag.** The `input`
  listener's gate names the `data-` attributes it covers, so a new one is invisible to
  Save and Discard until it is added. See *Unsaved changes* above.
- **Match on names, not ids**, whenever two copies of the data meet — and when that
  changes an id, move every reference to it in the same step.
- **Within one copy, link by id, never by name.** Names are for people and can change.
- **The app observes, it does not diagnose.** Where two figures move together, say so
  and name them; do not assert which moved the other.
- **Tone:** the app explains itself in plain sentences. Notes under a panel say why a
  number is what it is, not what the control does.

## Where the data came from

- `brews_1.xml` — BeerSmith BeerXML export: 66 brews, recipes, measured OG and FG,
  efficiency, fermentation schedule, carbonation, mash tun temperature and heat capacity
- `brews.bsmx` — BeerSmith's native file, which holds what BeerXML cannot: measured
  batch size, measured pre-boil volume and gravity, post-mash gravity. Volumes are in
  fluid ounces and every figure has a `_SET` flag — zero means BeerSmith is showing its
  own estimate, not a measurement, and those are skipped
- Inventory was transcribed from a screenshot; the `.bsmx` inventory figures are stale
  per-recipe snapshots and were not used

End-of-runnings gravity, mash pH and sparge runoff pH were never recorded in BeerSmith
— zero of 66 — so there is nothing to recover. Fields exist for them now.

## Open threads

- **Three other paths still bypass the dirty flag**, found alongside the 3.24.0 fix and
  deliberately left: loading an equipment or mash profile (`data-loadeq`,
  `data-loadmash`), and every structural edit made from the click handler — adding or
  removing a grain, hop, misc row or reading. Each writes to storage and renders, and
  none shows Save or asks on the way out. Same one-line shape as the slider fix, but
  the click-handler ones need a decision first: is adding a row an edit you should be
  able to discard, or is it structural and immediate?
- **BIAB arrived in 3.21.x from a separate thread and is not documented here.** The
  seeds are visible (`5 gal BIAB, full volume` equipment at 70% with 0.08 grain
  absorption and no deadspace, a `BIAB, full volume` mash with `waterMode:"full"`,
  `seedBiab()` running once, and BIAB in the recipe Method list), but whoever built it
  should write the section. Full-volume BIAB has no sparge, so its efficiency behaves
  differently from the profiles above
- `fermGal` in `sessionCalc` falls back `intoFermGal || postGal || batchGal`. When it
  reaches the last of those it is assuming the target volume was hit, and the resulting
  brewhouse efficiency looks exactly as authoritative as a measured one. On Chris's
  data that basis runs about 6 points off. Nothing on screen marks it as estimated
- Should a backup made before a rename be allowed to bring the old name back? Today it
  does (overlay: the backup's values win). The alternative is to let a newer rename win
  over an older backup by comparing `_u`.
- Batches do not yet record which revision of the base they were brewed from; the
  data is there (`revs` ids) to add it. The comparison view would be the obvious
  beneficiary — a column could say which revision it was brewed from
- No *restore this revision* on the base itself — Copy to a new base recipe is the way
  back today
- A comparison cannot be saved or shared; it is rebuilt from the selection each time.
  That is deliberate (nothing new in the sync document), but a "compare every batch of
  this recipe" shortcut from the recipe overview would save the selecting
- `compareNotes` has six rules. More are easy to add and easy to overdo; the bar is
  that a rule must point at something a brewer would act on
- Revisions are whole copies (~2–4 KB). Fine for years of normal use, but undo
  snapshots copy the library three times over; watch localStorage if revisions pile up
- In a batch whose name was hand-set, a base rename still renames the batch's inner
  recipe copy (seen only in BeerXML export). Raised, not changed
- The recipe editor still uses wide tables where the batch Bill uses compact rows
- Thermal volume correction (~4% shrink from boil to 70 °F) is not implemented
- No water chemistry or mash pH module; no carbonation calculator
- Garmin watch alerts: notification mirroring would work today and is maybe twenty
  lines; a Connect IQ app is a separate project
- Background images for visual character — raised, deliberately parked
- Splits exist in the model but Chris's real split batches have not been retrofitted
