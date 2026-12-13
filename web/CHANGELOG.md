# Changelog: published versions of the party-system model

This file lists the versions of the model published on the site: the web pages
`model.html` (English interface) and `model_ua.html` (Ukrainian interface) and
the NetLogo files `web/party-system_en.nlogox` and `web/party-system_ua.nlogox`.
The working model in `!political parties/model/` is separate: it holds the
versions under study (A and B) and their experiments, and it is not published.

**Numbering.** MAJOR.MINOR.PATCH. MAJOR changes when the published model
changes what it contains (for example, a new version of the model is added);
MINOR when the interface or the documentation changes in a way a user notices;
PATCH for corrections that change neither.

**Where the files are.** The current version is in `web/` and, as web pages,
in this folder (`model.html`, `model_ua.html`). Each earlier version is kept
whole in `web/old/<version>/` in the author's build folder (not on the site), with
the generator script that made it.
The generator of the current version is `_make_web_models.py`.

## 1.1.0 (2026-12-13), current

Interface only; the model is the same as in 1.0.0 (version A).

- The start group (Mustillo's check) spans both columns below the other
  groups; its five sliders stand in two columns.
- A short explanation under each group of controls and under each plot.
- The note under the world is shorter and split into four paragraphs.
- Check: the English and Ukrainian files again give exactly the same results
  as the version A file at every tick (same test as for 1.0.0).

## 1.0.0 (2026-12-13), in `web/old/v1.0.0/`

Version A of the model (the base) only.

- Built from the checked version A file
  (`!political parties/model/verification-B/party-system-A.nlogox`, read only)
  instead of the working model, which also holds version B.
- Removed from the interface and the code:
  - version B, the newness bonus: the switch `newness?` («новизна?») and the
    sliders `newness-size` («бонус новизни»), `newness-half-life`
    («згасання вдвічі за») and `newness-start` («новизна від виборів»), and
    the bonus in the voter's choice;
  - the check "entry at a constant rate": `constant-entry?`
    («вхід зі сталою частотою?») and `entry-rate` («частота входу»);
  - the saved histories (`run-to-election`, `history-file`) and the
    experiments that use them (`grow-histories`, `newness-from-history`,
    `check-same-seed-twice-newness`).
- Survival threshold: default 0.05, the value the study uses (the version A
  file still had 0.10); the Info tab says so.
- Info tab: a new section VERSION.
- Kept from 0.1.0: the regrouped interface, the note under the world, the list
  `map-shows` («мапа показує») with three views, the Ukrainian interface.
- Check: the English and Ukrainian files give exactly the same results as the
  version A file (survival threshold 0.05) at every tick: party positions,
  rules, valence, fitness, age, vote shares and all measures; 3 random seeds,
  1,500 ticks (100 elections) each, NetLogo 7.0.4 without the interface.

## 0.1.0 (2026-12-13), in `web/old/v0.1.0/`

First web version.

- Built from the working model (versions A and B), so it had the newness
  controls (version B, off by default) and the check "entry at a constant
  rate" (off by default).
- Regrouped interface: buttons top left, controls in labeled groups in two
  columns, monitors and plots to the right of the world, a note under the
  world on marks, colors and shades.
- The list `map-shows` («мапа показує»): voters, dissatisfaction or the
  chance of a new party, repainted after each election (display only, no
  random numbers).
- English and Ukrainian interfaces.
