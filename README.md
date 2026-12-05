# Ubuntu printing — KONICA_MINOLTA_206 (Konica Minolta 206 GDI over USB)

How the `KONICA_MINOLTA_206` classic CUPS queue was created on Ubuntu 26.04
(`resolute`), and every fix needed to make it print — including duplex.

> **Also here:** [konica206uri.md](konica206uri.md) (the PAPPL primary queue),
> [alpine-musl-test.md](alpine-musl-test.md) — a negative result: `245igdirf`
> loads and links on Alpine/musl but **cannot print**, and `konica206-native` is
> not a way around it. Read that one before attempting a musl port.
> [alpine-musl-reimplementation.md](alpine-musl-reimplementation.md) scopes the
> only remaining option — replacing the vendor filter in C — and says what to
> build first.

## Environment

| Item | Value |
|---|---|
| OS | Ubuntu 26.04 `resolute`, Ghostscript **10.06.0**, CUPS **2.4.16**, cups-filters **2.0.1** |
| Printer | Konica Minolta 206 (GDI, USB): `usb://KONICA%20MINOLTA/206?serial=A8A6041029423&interface=1` |
| Driver | `konica-minolta-245igdi-cups` **2.01**, installed from `BH225iGDILinux_201MU.zip` (`BH225iGDILinux_201MU/For_x86_64/konica-minolta-245igdi-cups_2.01_amd64.deb`) via `dpkg -i` |
| Vendor filter (patched, must be used) | `/usr/local/lib/konica/KonicaMinolta/245igdi/Filters/245igdirf` (+ `mtorf.ocm` via the `245igdirf.ocm` symlink) — **not** the stock `/usr/lib/cups/filter/…` copy |
| Queue PPD | `/etc/cups/ppd/KONICA_MINOLTA_206.ppd` — MakeModel `KONICA MINOLTA 206 (ICC-free, full-bleed retrofit)` |

## Architecture (why two queues exist)

```
GUI ──▶ cupsd (:631) ──▶ legacy-printer-app / konica206uri (PAPPL, :8000, primary queue)
                        classic CUPS queue KONICA_MINOLTA_206 (this doc, CUPS-2.x fallback)
                              │ pdftopdf → gstoraster (default) → 245igdirf → usb backend
```

> Note: an earlier local workaround forced `pdftoraster` (poppler) for the
> PDF→CUPS-Raster path; that override has been removed (see §2).

`konica206uri` (PAPPL) is the system default and primary queue; duplex there rides on
the IPP `sides` attribute. `KONICA_MINOLTA_206` is the classic native CUPS queue
documented here. Both contend for the same USB device — only print on one at a time.

## Queue creation

```sh
lpadmin -p KONICA_MINOLTA_206 \
  -v "usb://KONICA%20MINOLTA/206?serial=A8A6041029423&interface=1" \
  -P /var/lib/legacy-printer-app/ppd/KonicaMinolta-206-fullbleed.ppd \
  -D "KONICA MINOLTA 206" -L "USB" -E
```

Base PPD is the full-bleed retrofit PPD, then edited as described below
(`*DefaultPageSize: A4`, `*DefaultDuplexer: true`, ICC lines removed,
`*cupsFilter` pointed at the patched filter).

## The 4 stacked bugs and their fixes

All four had to be fixed — each one alone still produced no output.

### 1. Ghostscript 10.06 has no ICC support

`gs -sOutputICCProfile=…` fails with `Unrecoverable error: undefined in
.putdeviceprops`. The stock PPD references ICC profiles, so every job died in
`gstoraster`.

**Fix:** delete all `*cupsICCProfile` lines from the queue PPD
(verify with `grep -c cupsICCProfile …` → `0`).

### 2. `gstoraster` emitted 0 bytes with this PPD on gs 10.06 (override later removed)

`gs -sDEVICE=cups -c '<</.HWMargins…>>setpagedevice'` produced a 0-byte raster,
while poppler's `pdftoraster` rendered fine. As a workaround, the `gstoraster` MIME
mappings for the PDF/PostScript → CUPS-Raster path were temporarily disabled so
poppler (`pdftoraster`, cost 100) took over.

**Current/default state (restored):** the local override was removed and the system
was returned to the Ubuntu/cups-filters package default. `gstoraster` is preferred
(cost 99) over `pdftoraster` (cost 100) for the overlapping PDF→raster conversions,
including `application/vnd.cups-pdf -> application/vnd.cups-raster`:

`/usr/share/cups/mime/cupsfilters-ghostscript.convs` (package default):

```
application/vnd.cups-pdf	application/vnd.cups-raster	99	gstoraster
application/vnd.cups-pdf	image/pwg-raster		99	gstoraster
application/vnd.cups-pdf	image/urf			99	gstoraster
application/vnd.cups-pdf	application/PCLm		99	gstoraster
application/vnd.cups-postscript	application/vnd.cups-raster	175	gstoraster
```

> **Local override removed:** the previous `dpkg-divert` on
> `/usr/share/cups/mime/cupsfilters-ghostscript.convs` was removed and the
> package-default file restored (`sudo dpkg-divert --remove --local <path>` + restore
> the packaged file), then CUPS restarted. Verify with
> `dpkg-divert --list | grep ghostscript` (no output) and
> `grep gstoraster /usr/share/cups/mime/cupsfilters-ghostscript.convs`.

### 3. Stale colord profile broke color management

A stale `KONICA_MINOLTA_206___` profile made the ColorManager resolve an empty ICC
profile. Removed via D-Bus `org.freedesktop.ColorManager.Device.RemoveProfile`
(system bus). The device now reports no bogus profile.

### 4. AppArmor denied execution of the vendor filter (exit 113)

`audit: apparmor="DENIED" operation="exec" … 245igdirf`. Added to
`/etc/apparmor.d/local/usr.sbin.cupsd`:

```
  /usr/local/lib/konica/** Cxr -> third_party,
```

then `sudo apparmor_parser -r /etc/apparmor.d/usr.sbin.cupsd`.

## Final PPD state (`/etc/cups/ppd/KONICA_MINOLTA_206.ppd`)

```sh
sudo grep -n -E "^\*cupsFilter|^\*OCM_resourceDir|^\*DefaultPageSize|^\*DefaultDuplex|^\*DefaultDuplexer|^\*cupsBackSide|^\*DefaultResolution" \
  /etc/cups/ppd/KONICA_MINOLTA_206.ppd
# 39:*cupsFilter: "application/vnd.cups-raster 0 /usr/local/lib/konica/KonicaMinolta/245igdi/Filters/245igdirf"
# 50:*OCM_resourceDir: "/usr/lib/cups/filter/KonicaMinolta/245igdi"
# 51:*cupsBackSide: Rotated
# 136:*DefaultDuplexer: true
# 143:*DefaultDuplex: None            ← single-sided default; duplex is selected per job
# 158:*DefaultPageSize: A4
# 459:*DefaultResolution: 600x600dpi
```

Other relevant facts:

- `*ImageableArea A4/A4: "0 0 595 842"` — this PPD is **full-bleed** (normal
  margins live on the `konica206uri` real-margin driver, not here).
- `*Duplex DuplexNoTumble/Long Edge: "<</Duplex true/Tumble false>>setpagedevice"`,
  `*Duplex DuplexTumble/Short Edge: "<</Duplex true/Tumble true>>setpagedevice"`.
- `*OCM_resourceDir` is **required** for `245igdirf`: the closed-source filter
  resolves its halftones/OCM/config data relative to this directory. It must point
  at `/usr/lib/cups/filter/KonicaMinolta/245igdi`, which is a symlink to
  `/usr/local/lib/konica/KonicaMinolta/245igdi`. Without the line the filter opens
  `./Halftones/COPA.DEFAULT.600x600.hft` relative to CUPS's cwd (`/`) and exits with
  status 2; see Cause E below. (This is the line the `konica-retrofit` PPDs already
  carry; a PPD copied from elsewhere may be missing it.)
- `*cupsBackSide: Rotated` (line 51 once `OCM_resourceDir` is present) is **required
  for correct duplex orientation** — deleting it makes the back side print at the
  wrong edge. PPD comment lines must start with `*` (use `*%`); a `#` comment makes
  CUPS reject the PPD with `Missing asterisk in column 1`.
- `.Borderless` entries in `lpoptions -l` (e.g. `A4.Borderless`) are synthesized by
  `libppd`, not present in the PPD — ignore them.

## Duplex

Duplex is driven by the IPP `sides` option, mapped to `Duplex=DuplexNoTumble`
(`two-sided-long-edge`) in the filter environment. Verified by capturing the vendor
filter's output with a pass-through `tee` wrapper (removed afterwards):

| Test | Output | PJL |
|---|---|---|
| 1 page, `sides=one-sided` | 58,301 B, `DUPLEX=OFF` | baseline |
| 1 page, `sides=two-sided-long-edge` | 58,328 B | `DUPLEX=ON` + `BINDING=SHORTEDGE` |
| **2 pages, `sides=two-sided-long-edge`** | **116,600 B (≈2×)** | **`PAGESTATUS=START` ×2, `DUPLEX=ON` ×2, `@PJL EOJ`** |

CUPS log (`/var/log/cups/error_log`): `Sent 116600 bytes…`, `245igdirf exited with
no errors`, `Job completed` (jobs 269, 271 — physically confirmed duplex,
long-edge, correct).

Note: a **1-page** document printed with `sides=two-sided-long-edge` yields only the
front side — that is correct behaviour, not a bug (this exact misunderstanding once
looked like a duplex failure: `default-testpage.pdf` is 1 page).

```sh
# Simplex / duplex usage (default is single-sided):
lp -d KONICA_MINOLTA_206 -o media=A4 -o sides=one-sided file.pdf
lp -d KONICA_MINOLTA_206 -o media=A4 -o sides=two-sided-long-edge file.pdf
lp -d KONICA_MINOLTA_206 -o media=A4 -o sides=two-sided-short-edge file.pdf
```
## "Filter failed" — what it means, in detail

A CUPS print job is not sent to the printer directly. It passes through a
**chain of filters**, each converting the document one step closer to what the
printer hardware understands. For this queue the chain is:

```
your PDF ──▶ pdftopdf ──▶ pdftoraster (poppler) ──▶ 245igdirf (vendor) ──▶ usb backend ──▶ printer
```

CUPS runs every stage as a separate process and watches its exit status. If
**any** stage crashes or exits non-zero, CUPS stops the whole job, and the
printer/GUI reports **"Filter failed"** (stored as the queue's
`printer-state-message`). The message alone never tells you *which* filter
broke — the logs do:

```sh
sudo grep -a -iE "filter failed|stopped with status|Unable to start filter" \
  /var/log/cups/error_log | tail
```

Every failure below was observed on this machine, with its exact log
signature, root cause, and fix.

### Cause A — `gstoraster filter failed` (Ghostscript crashed, status 255)

Log signature (jobs 241–243):

```
E [Job 242] cfFilterGhostscript: Ghostscript (PID 5738) stopped with status 255
E [Job 242] gstoraster filter failed.
D [Job 242] PID 5730 (/usr/lib/cups/filter/gstoraster) stopped with status 1.
D [Job 242] PID 5731 (…/245igdirf) stopped with status 7.
… printer-state-message="gstoraster filter failed."
```

What happened, step by step:

1. The stock PPD contained `*cupsICCProfile` lines, so CUPS invoked Ghostscript
   with `-sOutputICCProfile=…`.
2. Ubuntu's Ghostscript 10.06 is built **without ICC support**, so it died with
   `Unrecoverable error: undefined in .putdeviceprops` (exit 255) — and, with
   this PPD's `setpagedevice` (HWMargins) applied, its `cups` device additionally
   emits a **0-byte raster**.
3. The next stage, the vendor filter `245igdirf`, received an empty raster and
   exited (status 7/9). CUPS reports the *first* failed stage, hence the message
   names `gstoraster` even though two stages died.

Fix (as applied at the time): delete the `*cupsICCProfile` lines from the PPD
(§1), **and** (temporarily) disable the two `gstoraster → cups-raster` MIME
mappings so poppler's `pdftoraster` renders instead (§2). The gstoraster
override was later removed to restore default Ubuntu behaviour (gstoraster
preferred over pdftoraster); see §2 for the current state.
A healthy run logs `pdftoraster … exited with no errors` (or `gstoraster` when
using the default) followed by `245igdirf … exited with no errors`.

### Cause B — `245igdirf stopped with status 113 (Permission denied)`

Log signature (job 247) plus a kernel audit line:

```
D [Job 247] PID 6845 (…/245igdirf) stopped with status 113 (Permission denied)
audit: apparmor="DENIED" operation="exec" … 245igdirf
```

What happened: the filter chain reached the vendor binary, but **AppArmor**
refused to let `cupsd` execute anything under `/usr/local/lib/konica/`.
Exit 113 is the giveaway — it means "denied at exec time", i.e. the filter never
ran at all (contrast Cause A, where the filter ran and crashed).

Fix (§4): the `Cxr -> third_party` rule in
`/etc/apparmor.d/local/usr.sbin.cupsd` plus `apparmor_parser -r`. Confirm with
`sudo journalctl -k | grep 'apparmor="DENIED"'` — after the fix, test prints
produce no new denials.

### Cause C — `Unable to start filter … No such file or directory`

Log signature (job 270):

```
E [Job 270] Unable to start filter "/usr/local/lib/konica/kwrap-dump.sh" - No such file or directory.
E [Job 270] Stopping job because the scheduler could not execute a filter.
```

What happened: this is the same class as Cause B (filter never ran), but the
reason is a **missing executable** rather than a denial. Here it was
self-inflicted — a temporary diagnostic capture wrapper was deleted while the
running `cupsd` still had it cached from the PPD. The general lesson: whenever
the `*cupsFilter` path in the PPD points at something that doesn't exist (or
isn't executable by `lp`), every job fails this way until the PPD is corrected
(`lpadmin -P …`) or the file restored, plus a `systemctl restart cups` so the
daemon drops its cached copy.

### Cause D (transient) — `pdftoraster … stopped with status 1`, `Cannot open raster stream`

Seen immediately after `systemctl restart cups` (jobs 264/266): `pdftoraster`
wrote only the 4-byte raster sync word and quit. This was cupsd serving jobs
while still reloading PPD/filter state — re-submitting the same job once the
restart settled printed fine. If you see it, wait a few seconds and reprint
before changing anything.

### Cause E — `245igdirf … status 2`, then `pdftoraster filter function failed`

Log signature (job 317):

```
D [Job 317] PID … (245igdirf) stopped with status 2.
D [Job 317] Sent 0 bytes...
E [Job 317] cfFilterPDFToRaster: Cannot write page 2 header
E [Job 317] pdftoraster filter function failed.
D [Job 317] PID … (pdftoraster) stopped with status 1.
```

What happened: the PPD had been rebuilt from a copy that lacked
`*OCM_resourceDir`. The vendor binary resolves `./Halftones/…` (and its OCM,
profiles and colorworlds) relative to the directory named there; without it it
tries `./Halftones/COPA.DEFAULT.600x600.hft` relative to cupsd's cwd (`/`), gets
`ENOENT`, and exits 2 before emitting any device data. `pdftoraster` then cannot
write the next page and dies with SIGPIPE — CUPS reports the *downstream*
failure (`pdftoraster filter function failed`), exactly like Cause A masks the
real failing stage.

Confirm with `strace`:

```
openat(AT_FDCWD, "./Halftones/COPA.DEFAULT.600x600.hft", O_RDONLY) = -1 ENOENT
exit_group(2)
```

Fix: add `*OCM_resourceDir: "/usr/lib/cups/filter/KonicaMinolta/245igdi"` to the
queue PPD and reload it (`lpadmin -p KONICA_MINOLTA_206 -P <ppd>`, or restart
cups), then reprint/restart the job. Verify the symlink exists:

```sh
ls -ld /usr/lib/cups/filter/KonicaMinolta/245igdi
# -> /usr/local/lib/konica/KonicaMinolta/245igdi
```

No root-level symlinks are needed — the vendor tree in
`/usr/local/lib/konica/KonicaMinolta/245igdi` is complete. To test the filter
without printing, generate a raster with `cupsfilter -p <ppd> -m
application/vnd.cups-raster file.pdf` and run `245igdirf` manually from `/` with
`PPD=<ppd>`; a healthy 1-page A4 simplex raster yields ~58,301 bytes of PJL and
exit status 0.

### Quick triage table

| What the log says | Meaning | Fix |
|---|---|---|
| `gstoraster filter failed`, Ghostscript status 255 | gs crashed (ICC / 0-byte raster) | PPD without ICC lines; if needed, temporary `pdftoraster` override via convs edit (§1, §2; override was later removed — default restored) |
| `245igdirf … status 113 (Permission denied)` + AppArmor `DENIED` | filter blocked at exec | AppArmor rule (§4) |
| `Unable to start filter … No such file or directory` | `*cupsFilter` target missing | fix PPD path / restore file, restart cups |
| `245igdirf … status 2` + `pdftoraster filter function failed` | missing `*OCM_resourceDir` (filter cannot find `./Halftones/…`) | restore PPD line + `lpadmin -P` / restart cups (Cause E) |
| `Cannot open raster stream` right after a restart | daemon mid-reload | wait, reprint |
| `… exited with no errors` + `Sent N bytes` + `Job completed` | healthy — not a failure | — |

## Backups (all kept on the machine)

| Path | Purpose |
|---|---|
| `/etc/cups/ppd/KONICA_MINOLTA_206.ppd.orig` | pre-edit copy |
| `/etc/cups/ppd/KONICA_MINOLTA_206.ppd.noicc` | ICC lines removed |
| `/etc/cups/ppd/KONICA_MINOLTA_206.ppd.O`, `.bak-20260805-084935` | older copies |
| `/usr/share/cups/mime/cupsfilters-ghostscript.convs.orig` | stock convs file |
| `/usr/local/lib/konica/KonicaMinolta/245igdi/Filters/245igdirf.orig{,2}` | pre-patch filter |

## Recreate from scratch (checklist)

1. `sudo dpkg -i konica-minolta-245igdi-cups_2.01_amd64.deb`
2. `lpadmin -p KONICA_MINOLTA_206 -v "<DeviceURI above>" -P <full-bleed PPD> -E`
3. Edit PPD: `DefaultPageSize A4`, `DefaultDuplexer true`, `DefaultDuplex None`,
   keep `*cupsBackSide: Rotated`, delete `*cupsICCProfile` lines, set `*cupsFilter`
   to the patched `245igdirf`, **and keep/add
   `*OCM_resourceDir: "/usr/lib/cups/filter/KonicaMinolta/245igdi"`** (Cause E).
4. Keep the package-default `cupsfilters-ghostscript.convs` (gstoraster preferred
   over pdftoraster). The earlier local workaround that disabled gstoraster for
   PDF/PostScript→CUPS-Raster was removed; do not add a `dpkg-divert` override
   unless you intentionally need to reproduce the old workaround.
5. Remove any stale `KONICA_MINOLTA_206___` colord profile.
6. Add the AppArmor `Cxr -> third_party` rule, reload the profile.
7. `sudo systemctl restart cups`, then print the simplex test, then the 2-page
   duplex test, and confirm `Sent … bytes` + `Job completed` in
   `/var/log/cups/error_log`.

## Appendix — `konica206uri` (PAPPL) notes that also apply here

- Server-side PAPPL driver IDs have **no** `-user-added-en` suffix; the real one is
  `konica-minolta--206--real-margin-retrofit-en` (`legacy-printer-app add` is broken
  on this box — empty device ID — so the queue is maintained via the state file).
- `LC_PAPER`/`LC_ALL=en_IN.UTF-8` in the `legacy-printer-app` override keeps A4;
  `media-col-default`/`media-col-ready*` in
  `/var/lib/legacy-printer-app/legacy-printer-app.state` must all be
  `iso_a4_210x297mm` (they once leaked `na_letter_8.5x11in`).
- Never send CUPS banner/test-page PDFs through the PAPPL queue (they wedge it);
  use the classic queue for those.
