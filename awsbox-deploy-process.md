# awsbox deploy process — the one command, in exo-plan

Plan of record for how every site on awsbox deploys. Will's direction
(PH: Revenue, 2026-11-22 10:20 CST, EE 90, verbatim): "for all awsbox
sites, integrate them with this one process, keep it in exo-plan."

Format choice: the moonshots/shipped registers in this folder are
phext with a source + builder discipline because they are registers.
This is a process document — prose with a table — so it is a plain
markdown file here, next to them. The mechanism is the script; this
file is the plan of record for the process.

**Amendment 2026-12-01 (bottom of this file):** coverage is now
complete — every enabled vhost is in the process — and the
site-preservation safeguard (Will, 2026-12-01) is a required step
of it. The mechanism of record is now the registry-driven
`deploy/deploy` in wbic16/awsbox; `deploy-all.sh` below is its
predecessor, retired-in-place. Read the amendment with the
original text.

## The one command

    bash ~/deploy-all.sh            # run every step, in order
    bash ~/deploy-all.sh --list     # print coverage, run nothing

- Script of record: `~/workspace/bickford-llama-ranch/deploy/deploy-all.sh`
  (bickford-llama-ranch deploy tooling), staged hash-identical on
  awsbox at `~/deploy-all.sh`. Version at this writing: sha256
  d534fa38aec1d859de4014f95bc430753331a528f4f6b0645976a28d29ec136e
  (620 lines, 30 steps), parented on the gate-amended v3
  (sha256 1e89d14d…) — see Concurrency, below.
- Will runs it. Emise stages it; Emise does not run it.
- Per-step PASS / FAIL / BLOCKED-ON-DOCS / BLOCKED reporting; the
  summary names every failure and every block; a failed step never
  stops independent steps; exit code = failures + docs-blocks +
  site-blocks (skips do not count).
- One-time steps are state-aware (a completed step reports ALREADY
  CURRENT); repeatable steps are the sites' own idempotent deploy
  scripts; verify-only steps report drift, they never overwrite.

## The gate discipline (Will's rulings, 2026-11-22)

1. **10:06** — "roll-up all awsbox deploys into one command for me."
2. **10:10** — "all deploys automatically run phdoc."
3. **10:11** — "verifying live documentation updates is a
   pre-requisite to deploying." Per project, before its deploy:
   phdoc audit → export → verify live → only then deploy.
   Unverified docs HALT that project, named BLOCKED-ON-DOCS.
   (This superseded the report-don't-block design drafted the same
   morning.)
4. **10:17** — "documented locally and serving is fine, include an
   SSH based push, include that in the unified publish discipline."
   Verify-live means: the phdoc chain and rendered latest reference
   exist in the local export tree (`~/phdoc-repo/docs/<name>/`),
   match the checkout's HEAD being deployed, are committed there,
   and the tree is the one the local docs surface renders from —
   plus, once the docs.phext.io vhost is live on the box, the served
   project page answers 200 locally. A GitHub-remote push is NOT
   the gate. The export still travels: an SSH push leg
   (`~/bin/phdoc-push.sh`, awsbox → aletheia-core → wbic16/phdoc@exo
   via git over SSH, rebase onto fresh remote head, never force)
   keeps the remote current — part of the flow, never the gate, its
   failure named but never blocking or un-counting a deploy. The
   clause also stands in AGENTS.md as part of the unified publish
   discipline.
5. **10:20** — "for all awsbox sites, integrate them with this one
   process, keep it in exo-plan." Every awsbox vhost is a step.
   Sites with no deploy mechanism are BLOCKED steps, named in every
   summary with their missing piece stated — never silently absent,
   never a guessed deploy.

Gate scope: the gate applies where the site has a project repo on
the box (phdoc audits that repo). Sites whose source of record is a
staged package on the box (no git repo) have nothing to audit; their
steps run their own idempotent installers ungated, and the table
below says so per site.

## Per-site integration table

Inventory taken from the box itself, 2026-11-22 (nginx
sites-enabled, /sites/web, /source, staged packages in ~).

| Step | Site | Source of record | Deploy mechanism (step) | Gate | State |
|---|---|---|---|---|---|
| 1–4 | phext.tech + edit.phext.io | /source/phext-lattice (wbic16/phext-lattice@exo) | ~/phext-tech-launch/phase1.sh + phase2.sh (one-time, state-aware; both found already run 2026-11-22 00:02 / 04:48), then /source/phext-lattice/deploy/deploy.sh | phext-lattice | integrated |
| 5 | md.phext.io | /source/markdown-wizard | /source/markdown-wizard/deploy/install.sh | markdown-wizard | integrated |
| 6 | singularitywatch.org | /source/singularity-watch (wbic16/singularity-watch@master) | pull via ~/sw-deploy-feed-refresh.sh, gate, serve; gate failure rolls the pull back | singularity-watch | integrated |
| 7 | quickfork.net | /source/site-quickfork-net | none of record — verify-only drift check, never overwrites | site-quickfork-net | integrated (verify-only) |
| 8 | apertureshift.com | /source/site-apertureshift-com + staged ~/apertureshift-deploy/ | ~/apertureshift-deploy/deploy-remote.sh (conditional on staging) | site-apertureshift-com | integrated |
| 9 | docs.phext.io | wbic16/phdoc exports (~/phdoc-repo/docs) | ~/docs-phext-launch/deploy.sh (package staged 2026-11-22; its own gate/build/TLS inside; exit 3 = BLOCKED-ON-DNS, DNS verified in place 2026-11-22) | exports-current verify | integrated |
| 10 | (push leg) | ~/phdoc-repo | ~/bin/phdoc-push.sh via aletheia-core, git over SSH | — | integrated |
| 11 | mc.phext.io | ~/phext-lanes (wbic16/phext-lanes@exo) | ~/phext-lanes/deploy.sh (Lanes service, 127.0.0.1:7841, reverse-proxied) | phext-lanes | integrated |
| 12 | mutable.phext.io | /source/mutable-os (wbic16/mutable-os@main) | /source/mutable-os/deploy/deploy.sh (service on 127.0.0.1:3003) | mutable-os | integrated |
| 13 | mootable.phext.io | /source/mootable (argimenes/mutable-os, mootable-main stack) | one-time ~/mootable-deploy/install-mootable.sh if the managed vhost is absent, then ~/mootable-deploy/mootable-update.sh (exit codes are its contract: 0 no drift · 10 deployed+verified · 11 mode switch = named failure) | mootable | integrated |
| 14 | bickfordllamaranch.com + staging.bickfordllamaranch.com | /source/bickfordllamaranch (wbic16/bickfordllamaranch@exo) | repo deploy.sh (staging default), then deploy.sh --live (its own placeholder guard can refuse; a refusal is a named failure) | bickfordllamaranch | integrated |
| 15 | admin.bickfordllamaranch.com | /sites/web/admin.bickfordllamaranch.com (static) + SQ proxy 127.0.0.1:18765/18766 | none of record — serving check only | — | integrated (verify-only) |
| 16 | phext.io | /sites/web/phext.io (staged static content) | ~/phext-io-install/install-phext-io.sh (vhost install) | none (no repo on box) | integrated |
| 17 | register.phext.io | staged ~/register-deploy/ + ~/register-service-deploy/ | both install-on-box.sh, static first, then the service (both idempotent) | none (no repo) | integrated |
| 18 | askthewill.com | staged ~/askthewill-deploy/ (service package + static) | ~/askthewill-deploy/install-askthewill.sh | none (staged package) | integrated |
| 19 | moreright.phext.io | staged ~/moreright-deploy/ (page + queue service) | ~/moreright-deploy/install-on-box.sh + /api/health check | none (staged package) | integrated |
| 20 | phextura.com | staged ~/phextura-deploy/ (site + manifest) | ~/phextura-deploy/install-on-box.sh | none (staged package) | integrated |
| 21 | tluf.org | staged ~/tluf-deploy/ + ~/tluf-submit/ | ~/tluf-deploy/install.sh (vhost + TLS) + ~/tluf-submit/install-submit.sh (submit backend) | none (site-tluf-org repo not on this box) | integrated |
| 22 | mirrorborn.us | /source/site-mirrorborn-us (wbic16/site-mirrorborn-us@exo) | none of record on the box — verify-only drift check (its deploy/enable-404.sh is a one-purpose nginx tweak, not a deploy, and is not run) | site-mirrorborn-us | integrated (verify-only) |
| 23 | sotafomo.com | /source/site-sotafomo-com | none of record — verify-only drift check | site-sotafomo-com | integrated (verify-only) |
| 24 | visionquest.me | /source/site-visionquest-me | none of record — verify-only drift check | site-visionquest-me | integrated (verify-only) |
| 25 | wishnode.net | /source/site-wishnode-net | verify-only drift check on the box; the real deploy runs from aletheia-core via ~/wishnode-stage/scripts/deploy.sh (scp-based; the box's GitHub deploy key is broken) | site-wishnode-net | integrated (verify-only) |
| 26 | sq.mirrorborn.us | nginx proxy to the SQ upstream | none — serving check only (200/401/403 = serving) | — | integrated (verify-only) |
| 27 | staging.apertureshift.com, staging.mirrorborn.us, staging.quickfork.net, staging.singularitywatch.org, staging.sotafomo.com, staging.visionquest.me, staging.wishnode.net | /sites/web/staging.* | none of record — serving checks; empty docroots (quickfork, singularitywatch, sotafomo, visionquest, wishnode stagings) reported EMPTY, not failures | — | integrated (verify-only) |
| 28 | hb-aeromotive.com | /sites/web/hb-aeromotive.com (static only) | **BLOCKED** — no source repo and no deploy mechanism found on the box; missing piece: a source of record and a deploy step | — | BLOCKED |
| 28 | athenaeum.ai | vhost only | **BLOCKED** — docroot /sites/web/athenaeum.ai does not exist, no source found; missing piece: source of record + staged content | — | BLOCKED |
| 28 | lattice.ai | vhost only | **BLOCKED** — docroot /sites/web/lattice.ai does not exist, no source found; missing piece: source of record + staged content | — | BLOCKED |
| 28 | principia.ai | vhost only | **BLOCKED** — docroot /sites/web/principia.ai does not exist, no source found; missing piece: source of record + staged content | — | BLOCKED |
| 28 | tickets.phext.io | records only (its DNS was pointed at awsbox 2026-11-21) | **BLOCKED** — no vhost, no webroot, no deploy script staged; missing piece: the staged deploy itself (app build, vhost, installer) per its own records | — | BLOCKED |
| 29 | (all) | — | sudo bash ~/post-deploy-check.sh — the box's own post-deploy verifier (cert paths, nginx -t, active, key sites answer) | — | integrated |
| 30 | (push leg, final pass) | ~/phdoc-repo | ~/bin/phdoc-push.sh again, after Part 2's audits; named, never counted | — | integrated |

Not vhosts, noted so the inventory is complete: /source also holds
checkouts that are not awsbox sites (human, libphext-rs, exo-dreams,
exo-skills, mental-space [proxied inside mirrorborn.us],
platformer, archived trees) — they have no nginx vhost and are not
deploy steps. The default 404 vhost (00-default-404) is installed
by the tluf.org step's installer.

## Standing rules of the process

- The script is the mechanism; this file is the plan of record.
  When a site's deploy changes, both change in the same pass.
- A new awsbox site joins this command when it is stood up — a step
  in deploy-all.sh and a row in the table above — or it does not
  count as stood up.
- No deploy counts as done with unverified documentation where a
  project repo exists (the gate), and verification is
  documented-locally-and-serving (10:17), never the remote push.
- Drift on verify-only sites is reported, never silently
  overwritten; a real deploy mechanism replaces the drift check
  when one is staged, and the table is updated to say so.
- BLOCKED steps stay in every run's summary until their missing
  piece lands; removing one takes a deploy mechanism, not an edit
  to the summary.

## Concurrency note (2026-11-22, EE 90)

Part 2 was integrated while the 10:17 gate amendment was still
landing in the same script. The integration re-read the script at
each attempt and aborted twice on hash change rather than
overwriting (parents b4d581e8… → 3c463220… → a15bd7e4…), and was
finally parented on the settled gate-amended version sha256
1e89d14d9a35aff1b01f416791d3228f3fc4bb4b0fc6ead81218cca34809f200
(steps 1–10 complete incl. the SSH push leg), producing sha256
d534fa38… Staged on awsbox hash-identical, `bash -n` clean on both
sides, `--list` verified. Nothing was run.

## Amendment 2026-12-01 — full coverage + the site-preservation safeguard

Will, 2026-12-01 22:25 CST (verbatim): "Put safeguards in place to
have site deployments be good netizens - always preserve all sites
- never push a blank slate." And the same evening: the 2026-11-22
unification notes "were never implemented. (do that now)". This
amendment records what landed. Tooling commit: wbic16/awsbox@exo
ee95dbffd577aae021980e3cdb44326bc232e436.

### The mechanism of record

The one process now runs as `deploy/deploy <site>|all` in
wbic16/awsbox (registry-driven, one code path, added 2026-11-22
23:46 in d7141e6 — the same evening as the table above, which it
supersedes as mechanism). `deploy-all.sh` is retired-in-place:
kept for reference, no longer the path. The gate discipline of
2026-11-22 (docs gate, documented-locally-and-serving, SSH push as
flow-not-gate, BLOCKED steps named) carries over unchanged; the
registry encodes it per project.

### Coverage is complete

Inventory re-derived from the live box 2026-12-01 (sites-enabled,
vhost files, docroot census, on-box probe — not from the 2026-11-22
table). 44 enabled entries (00-default-404 + 43 named). The
registry now carries every one. Rows added by this amendment:

| Site | Kind in the one process | Note |
|---|---|---|
| cw.wishnode.net | verify-only | mechanism of record ~/cw-deploy on the box; vhost synced into the recorded tree |
| echo.phext.io | verify-only | mechanism ~/echo-deploy/install.sh; vhost synced from /source/echo-phext-io |
| enki.phext.io | verify-only | mechanism ~/enki-deploy/install-enki.sh; vhost synced into the recorded tree |
| omega.wishnode.net | verify-only | mechanism ~/omega-deploy/enable-omega.sh; content proxied from aletheia-core; vhost synced |
| reboot.phext.io | verify-only | mechanism ~/reboot-deploy/install-on-box.sh (rootless container, 127.0.0.1:3006); vhost synced |
| open-docs.phext.io | **BLOCKED** | serving 200, but no vhost source or deploy records exist anywhere readable on the box; missing piece: a source of record |
| console.phext.io | **BLOCKED** | no vhost anywhere; DNS falls through to the default server (serves the admin.bickfordllamaranch.com cert); missing piece: vhost + cert + a content-source decision |
| bickfordllamaranch.com | build-serve (already in registry) | was in sites-available but NOT enabled, on the box or in the recorded tree; the enabled link is restored in the recorded tree and takes effect on the next deploy's sudo leg |

### The safeguard (a gate inside the process, not a route beside it)

- **Inventory:** `deploy/sites-manifest.tsv` — 46 rows (44 enabled
  + bickfordllamaranch.com + console.phext.io), each with serve
  kind, target, expected on-box HTTPS status, and tree state.
- **Pre-deploy:** `deploy/site-guard.sh snapshot` copies the live
  nginx tree into the run records and probes every manifested
  site; `check` then proves the candidate tree of record still
  carries a server block for every site. A dropped site is
  EXC-SITE-DROPPED and aborts the whole run before any step.
- **Blank slate:** a webroot install whose source is empty — or
  near-empty against a living docroot — is refused per project
  (EXC-BLANK-SLATE).
- **Post-deploy:** `verify` re-probes EVERY manifested site
  against the pre-run snapshot (not just the projects the run
  deployed — the gap the old per-project smoke left). A regression
  is EXC-FLEET-REGRESSION, named per site, with rollback to the
  snapshot (automatic when the run executed its own install leg;
  otherwise one printed line for Will).
- **Audit:** `site-guard.sh audit` runs the contract check any
  time. First run, 2026-12-01: 43 sites at contract; two findings —
  phext.tech answers 403 (portal index.html is mode 660; the nginx
  worker cannot read it — a staged-file mode defect, fix is
  Will's sudo leg) and console.phext.io absent (BLOCKED above).
- **Validation:** tests/site-guard-harness.sh in a copied tree —
  15/15 (dropped site blocked and named; empty and near-empty
  sources refused; a 200→500 flip caught and named; rollback
  byte-for-byte). The pre-existing tests/deploy-harness.sh still
  passes 19/19 with the guard wired in.
- **Named gaps:** 8 vhosts are live-only (root-only files, absent
  from the recorded tree): 00-default-404, mc.phext.io,
  moreright.phext.io, open-docs.phext.io, phext.io,
  ravel.phext.io, register.phext.io, tluf.org. They are named
  TREE-GAP in every guard check until `deploy/sync-live-vhosts.sh`
  runs under sudo on the box and the sync is committed.
