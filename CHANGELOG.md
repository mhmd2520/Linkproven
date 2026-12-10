# Changelog

All notable changes to LinkProven (formerly PingPair) are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.1.5] - 2026-12-10

The stable release: every bug known at release time is fixed.

### Fixed

- **PDF reports draw text in any script.** A name, site or note typed in
  Arabic, Hebrew, Cyrillic, Greek, Chinese, Japanese or Korean, and an
  adapter name from a localised Windows, came out of a PDF as empty boxes.
  Arabic is now joined and reads right to left, a long right-to-left value
  wraps in the right line order, and symbols (✓ ⚠ ▲ Σ) draw. The ▲ in the
  figure caption had been a box in every PDF. Word, Excel and text reports
  were never affected.
- **A profile's control port is the one Prepare opens and checks.** The
  firewall check, its "Open" fix and the Linux server script all used 5202
  whatever port the profile set, so a custom port passed the check but was
  blocked. A rule for a custom port is also removed by Reset all settings.
- **"Keep new IP" keeps it.** When this PC's address changed outside
  LinkProven, choosing to keep the new one did nothing, and the next check
  flagged it again. Keep now saves it as this PC's custom IP configuration;
  the buttons name both addresses.
- **A profile's report settings are used.** Applying a profile ignored its
  report section (formats, file name pattern, folder), and Save As wrote the
  defaults instead of the settings in use. A report folder that is not safe
  to write to is refused, as on the Report step.
- **The custom subnet refuses unusable masks.** 0.0.0.0 and 255.255.255.255
  passed Prepare's field and only failed when the address was set.
- **The Server's event log names each finished case.** A "case done" line
  showed the raw case label; it now reads "600 B @ 90 Mb/s" like the rest.
- **One spelling for the unit: Mb/s.** Charts, tables, reports and Help mixed
  "Mbps" and "Mb/s". Excel sheet names keep "Mbps" (Excel forbids "/").

### Removed

- An unused role-picker dialog left over from before the Prepare step.

## [3.1.4] - 2026-12-10

### Fixed

- **No small window during the launch splash.** In the installed app a small
  empty "LinkProven" window appeared for about a second while the splash was
  on screen, then vanished as the app opened. It was the portal's
  "Create account…" and "Forgot password?" buttons, shown before they were
  placed in their row. A test now builds the window with the cloud as the
  installed app has it.

## [3.1.3] - 2026-12-10

### Fixed

- **Memory clean-up keeps up in long sessions.** 3.1.2 moved clean-up to the
  window's thread, but on the Python the app ships with it never reached the
  oldest objects, so a page rebuilt after a role switch or a Configure Apply
  stayed in memory until the app closed. A report save no longer runs a
  clean-up on its background thread either.
- **A custom IP set on Prepare is the one the test uses.** "Use a custom IP
  configuration" passed the checks and set the address, but the Server still
  listened on, and the Client still sent from, the profile's address.
- **Configure shows the limits reports are judged by.** After a restart the
  armed reference values (and the Multi-Client values) were in force but
  Configure showed the defaults, and the next Apply cleared them silently.
- **Only one LinkProven at a time.** A second window could turn Wi-Fi back on,
  or reset the test adapter to DHCP, under a running sweep. It now says
  LinkProven is already open.
- **A case with no datagrams received reads "not recorded".** When the Server
  counted nothing (UDP blocked, a stalled link) reports showed 0.000 % loss
  and 0.000 ms jitter; the live view already said not recorded.
- **Stopping a sweep is not a failure.** The case your Stop cut short lit red,
  played the loss sound and counted as failed; it is now left out, as the
  report does. In Loopback a Stop at a case boundary no longer runs that case
  to the end first.
- **No green light without a verdict.** With nobody judging (Loopback,
  validation off, TCP) a finished case lit the PASS green; it now shows a blue
  "done" light. History reads INCOMPLETE, not PASS, for a session whose test
  point ran nothing, and Prepare's Loopback IP row reads SKIP.
- **The Server screen notices a lost Client.** A Client gone mid-sweep left
  the case "running" and the page titled "not listening".
- **History:** "Only runs with failed cases" keeps runs that failed cable
  validation; loss figures come from the datagram counts, as in reports; a
  file with a time zone in its start time no longer breaks the comparison
  export; Verify refuses a hostile file cleanly; closing the app or the demo
  can't hang on a slow network folder.
- **Saving from the Report step** into a one-off folder no longer makes that
  folder the default (the Run page's rule since 3.1.1).
- **Profiles:** subnet masks must be a real mask (/1 to /30) and addresses
  IPv4; the control port can't be 5201, the port a sweep's iperf3 always
  uses; fping options are range-checked; changing the payloads or bandwidths
  clears the saved case subset instead of quietly re-mapping it.
- **Prepare:** "Set the correct IP" works on the same adapter as the cable
  check; the getting-started checklist updates when the checks finish; the
  mismatch banner and the Wi-Fi row name the right places and buttons.
- **Cloud:** runs queued under another account no longer show as waiting to
  upload.
- **Look and wording:** units keep their case in headings ("Mb/s", not
  "MB/S"); the segment and template dialogs no longer clip at small sizes;
  the segment tally never pairs a tick with FAIL; Multi-Client's chip says
  "CAPACITY OK"; Plan's table rule runs under the Status column; the old
  "Single-Client" name is gone from the app and Help.

## [3.1.2] - 2026-12-10

### Fixed

- **A rare crash while the app is busy in the background.** Python's memory
  clean-up could run on a background thread (the Prepare checks, a report
  save) and free part of the window there, which Windows reports as a crash.
  Clean-up now runs only on the window's own thread.
- **A saved case subset no longer leaves Run greyed out.** A subset saved on a
  bigger plan (say cases 15-20 of 20) that outlived a smaller one (10 cases)
  picked no case at all, with no reason given. The Run page now keeps the
  cases the plan still has, or runs every case when none are left, and the
  status line says which saved cases were dropped.
- **A finished run always reaches you.** If the Report step failed to show a
  finished run, the app still moved to Report, which then showed nothing. Now
  the Run page keeps the front and slides in its summary sheet instead.
- **A test-point session you chose not to save can be saved later.** Report
  now offers Save report for a finished session too, and it saves the whole
  session (before, a skipped session could not be saved at all).
- **Tooltips show names exactly as written.** A test point, campaign, photo
  caption, the Server's error message or a saved report's field that held
  something like `<b>` was drawn as formatting in its tooltip. Tooltips with
  such text now show it as typed: in Plan, History, the Run page's case
  details, the readiness checks and the collapsed warning chip.

### Changed

- **The Run step on Loopback says what Loopback is.** It used to read "The
  Client drives every case; the Server follows over the control channel",
  which describes two laptops. On Loopback it now reads "Loopback: both ends
  run on this PC over 127.0.0.1, a trial of the whole sweep. No cable is
  judged."
- The demo runs (History's demo data, Help and the website's screenshots) are
  named after the time they were recorded, so a demo run's name and date agree.
- Engineering, no visible change: the Run page's case selection is a plain
  model instead of a hidden table; finished runs reach Report through a
  signal; step headers own their buttons; the steps are looked up by name.

## [3.1.1] - 2026-12-09

### Fixed

- **No more windows flashing around the launch splash.** While the app built
  its main window behind the splash, about twenty small pieces of it (step
  numbers, section notes, the readiness box, the portal line) opened as their
  own windows for a moment. Now only the splash appears, then the app.
- **No false "External IP change detected" after a restart.** Closing the app
  puts the test adapter back on automatic (DHCP), as designed. The next launch
  then reported that change as made outside LinkProven, and offered the Wi-Fi
  address as the new IP. LinkProven now forgets the old address when it
  reverts the adapter itself. The prompt also only ever offers the test
  adapter's own address, never the Wi-Fi one.
- **Both buttons on that prompt now show a result.** "Restore previous" used
  to set the IP without a word, and the checks kept showing the old failure, so
  it looked as if nothing had happened. "Keep new IP" gave no sign either. Each
  button now shows a short confirmation and runs the checks again.
- **Readiness box after a role switch.** Switching from Loopback to Client or
  Server now shows the box and reads the laptop straight away.
- **Prepare picks the right adapter everywhere.** The cable check, the
  readiness read and Reset all use the adapter "Set the correct IP" changed,
  so a docked laptop no longer checks its office NIC. The Wi-Fi fix turns off
  the radio that holds an address. A custom IP is what the role warning judges.
  Ping follows a role switch, and unticking the custom server address clears
  it.
- **Reset all settings also signs this PC out of the portal.** Before, runs
  kept saving with portal upload quietly off. Uploaded runs stay in the portal.
  Reset now re-enables only a Wi-Fi adapter LinkProven turned off.
- **A lost case is reported once and never counted.** When the Client
  vanished or the cable was pulled mid-case, the Server logged the error twice
  ("case 1: case 1: …") and still counted the case as done.
- **The app can no longer crash on close or role change** when a Server or
  Multi-Client worker is slow to stop. The Client no longer spins a CPU core
  while a message waits mid-case.
- **History agrees with the report.** A stopped or partial run now reads
  INCOMPLETE (not PASS). Datagram counts that were never recorded show as not
  recorded, not "none lost". The diff pairs cases by payload and bandwidth, so
  runs on different test plans compare the right cases.
- **Report numbers.** The Report step's case table never prints 0.000 beside
  a real loss, and its colours come from the reference verdict, never a green
  the reference didn't give. Text reports keep their decimals ("10.00", not
  "10"). Long names no longer overflow the PDF sign-off table. Re-issuing an
  old report with damaged numbers works. Excel stores statistics as numbers.
- **Configure keeps a profile exactly.** Apply and Save As used to round or
  clamp some limits (a 0.004 % loss limit became 0.00 %). Save As now includes
  a JSON edit made just before it. Repeated payloads or bandwidths, the same IP
  for both laptops, and one port for both channels are refused. The summary
  card names the picked profile. The Multi-Client server follows the profile
  unless you type one.
- **A one-off save folder stays one-off.** The save prompt's folder becomes
  the default only when "Don't ask me" is ticked.
- **Updates.** A failed in-app update is now reported at the next start. An
  install folder with "%" in its name no longer breaks the update. An update
  is refused, with a clear message, while a second LinkProven window is open
  from the same folder (its locked files made the install fail half-way).
- **Report step layout.** "Show the result charts" and "Show cable
  validation" sit right under the cases again; only the opened panels span the
  page below. Help, the first-run tour and the website show the 3.1.1 app, and
  the demo runs now carry real datagram counts, so History's loss grid shows
  numbers instead of "not recorded".
- **Configure names the same criteria as Report.** Its summary said "judged on
  5 criteria" while Report judged four; both now say "the four criteria".
- **Look and feel.** Word spaces no longer vanish in bold labels ("UDPloss").
  On Report, the result charts and cable validation span the page instead of
  scrolling sideways, and the case table's headers fit. The validation matrix
  follows the theme. Greyed IP fields are readable. Reference rows have room.
  The role warning shows once on Prepare. The command palette names steps, not
  old tab names. Smaller fixes: dialog text wraps, a History row no longer
  shifts when ticked, "1 cable" no longer counts the empty-list note, and the
  log preview ends in "…".

## [3.1.0] - 2026-12-09

**Reports in Fibre Code Light.** Every saved document now matches the app's
Light theme: Word, PDF, Excel, the chart images, certificates, History
comparison reports and Multi-Client reports. Nothing is measured or judged
differently, and sidecars stay at schema 13.

### Changed

- **One light palette, taken from the app.** Report colours now come from the
  same Fibre Code tokens as the app's Light theme, so the two cannot drift
  apart. The old navy and cyan are gone. Body text and headings use the app's
  ink, the wordmark reads "Link" in ink and "Proven" in the accent blue, as in
  the app, and links use the accent.
- **Light table headers.** Header rows are pale grey with dark bold text and
  a blue line underneath, in every format (they were solid navy with white
  text). Pass, repeat and fail rows use the app's verdict colours as pale fills
  that still read in a greyscale print.
- **Light figures.** The case matrix, the lost-datagrams-per-second strip and
  the optional insight charts are drawn on the app's light chart panel instead
  of dark navy. The appendix charts use the accent blue and the report
  typeface (Archivo), and number cases 1, 2, 3 rather than 2.5, 5.0, 7.5.
- **The app icon in the report header.** The header shows the app icon's
  shaded pulse and dots (without its rounded tile), the same artwork as the
  app, the site and the phone apps; it was the older flat line. In PDFs it
  is drawn as vector shapes, so it stays sharp at any zoom (a picture of it
  looked jagged when a viewer showed the page small).
- **A sharper app icon at small sizes.** In the taskbar, the title bar and
  small desktop icons (16 to 64 px), the tile's edges and the pulse line now
  sit on whole pixels; before, each edge fell between two pixel rows and
  blurred into a soft band, so the icon looked fuzzy beside crisp ones.
- **History comparison reports** use the same palette and typeface; they still
  carried an older navy and Word's built-in table style.

## [3.0.2] - 2026-12-08

### Fixed

- **A new app icon shows without a sign-out.** Windows keeps an app's icon in
  a cache by the app's path, and an update replaces LinkProven in the same
  folder, so after 3.0.1 the desktop shortcut kept the old navy icon. The
  installer now tells Windows to refresh its icons when it finishes, and the
  app does the same the first time a new version starts, which covers
  updates installed from inside the app.

## [3.0.1] - 2026-12-08

### Changed

- **A white app icon on Windows.** The `.exe`, the installer, the desktop and
  Start-menu shortcuts, the taskbar and the title bar now show the logo on the
  white tile, the same icon as the 3.0.0 iPhone and Android apps (it was the
  navy tile). Windows may keep showing the old icon on an existing shortcut
  until its icon cache refreshes: sign out and back in, or run
  `ie4uinit.exe -show`.

## [3.0.0] - 2026-12-07

**Fibre Code: a redesigned Windows app.** The ten tabs become six steps in the
order a test is done (Prepare, Plan, Configure, Run, Report, History), with
Help & About beside them. Each step's page is rebuilt to its signed-off
design. Nothing is measured or judged differently: sidecars stay at schema
13, the control channel is unchanged, and the settings and the Reports folder
carry over from 2.7.0.

### Changed

- **Six steps instead of ten tabs.** *Prepare* holds the readiness checks and
  the Ping check, with the role, laptop readiness and appearance beside them.
  *Plan* holds the campaign and its test points, and the record details that
  were on Save Options. *Configure* is one column: cases, network, cable
  validation, reference values and the report settings (formats, auto save,
  folder, file name), with a live summary of the run. *Run* has a mode switch
  for Sweep, Screen, Soak and Multi-Client. *Report* opens by itself when a
  run ends: the verdict, the criteria, the files and the results and
  validation charts. *History* compares saved sweeps.
- **Run.** Click a port on the patch panel to include or skip a case. The
  button reads *Run full sweep*, or *Run subset* when cases are skipped. The
  live log is a drawer at the bottom. F5 runs and Esc stops in every mode.
  Screen and Soak are pages of the Run step now, not separate windows.
- **The Server page** puts Start / Stop / Restart in the header, shows the
  Client's sweep as it runs, and keeps the event log in a drawer. The event
  log reads in sentences ("Case 10 of 20 started · 600 B @ 90 Mb/s").
- **Multi-Client** puts Run or Stop in the header and names the load and its
  capacity verdict at the top. The default load is now 30 clients ×
  20 Mb/s (was 30 Mb/s), which fits a 1 GbE network card.
- **History** compares runs with one metric picker instead of ten chart
  tabs. The chart's legend sits under the chart, not over the lines, and a
  grid under it shows datagrams lost, newer run minus older.
- **Look.** A new Light theme is the default, with Dark and System; Low light
  is gone (a saved Low light opens as Dark). Archivo is used throughout, with
  JetBrains Mono for data, in the app and the reports. Number fields are
  drawn like text fields, with the unit at the right and no step arrows (the
  Up and Down keys still step).
- **Help and the first-boot tour** are rewritten for the six steps, with new
  diagrams and screenshots. The guide is grouped as Start, The six steps,
  Going deeper and Reference.
- Every message, tooltip and status line that named a tab now names the step.
- A run nobody judges (validation off, Loopback or TCP) counts its cases as
  *done* and *failed* under the patch panel, on the Client and the Server,
  never PASS.
- History's *More filters* link shows how many folded filters are in use.
- The profile and campaign pickers' arrow keys move only between profiles
  and campaigns. They no longer run Import config… or New campaign….
- The tick and the drop-down arrows are drawn from memory. The app no longer
  writes them to the user's cache folder.

### Fixed

- A case the validation grid couldn't judge (loss not recorded) lit green
  on the patch panel. It now lights amber, as on the timeline.
- History read PASS for a run with cases that weren't evaluated. It now uses
  the report's word: INCOMPLETE, MARGINAL, FAIL or PASS.
- Report > Retest could start while a test was running, and a refused
  Retest marked the next ordinary run as a retest.
- The certificate button wrote from the run in memory, not the saved
  record, so its record hash could disagree with the files. It now writes
  from the saved record, through a temporary file, and refuses a folder
  that is a link.
- Report > Save report was offered for a session, where only the last test
  point is still in memory.
- The Reference strip's *Edit…* did nothing on the Run and Multi-Client
  pages. It opens the Configure step.
- After a profile Apply or a new run, the Report step could show one run's
  verdict beside another run's charts. It now shows the charts only beside
  the run that drew them.
- Report > Open on a file that was moved or deleted did nothing. It now says
  so, and the file's row reads *missing*.
- Configure's summary card didn't change when a report format was ticked.
- Header buttons could open as small windows of their own before the step
  header took them.

## [2.7.0] - 2026-11-23

Closes every open item from the 2026-11-22 security review, the control
channel's no-token follow-ups and the 2.5.0 architecture follow-ups. Sidecars
stay at schema 13; a run without an agent token produces the same reports as
2.6.1.

### Added

- **Reports say whether the Server proved itself.** When a sweep ran against
  the Linux agent with a token and the agent proved it holds the token, the
  saved `.json` records `"server_proven": true` and the Word, Excel, PDF and
  text reports gain a "Server authentication" line. A multi-point session
  reads "... at k of n test points". Without a token nothing changes. (The
  CSV stays a data file and the cable certificate is unchanged.)
- **"Server is the Linux agent" switch** on the Config page, per profile and
  on by default. Turn it off to keep the saved token but run against a
  Windows laptop or phone Server, which is then not sent the token.

### Security

- **The agent token is encrypted at rest** with Windows DPAPI (this Windows
  account only) in the same setting. A plain token saved by 2.6.1 or earlier
  is encrypted the first time it is read. A token that cannot be encrypted is
  not saved; one that cannot be decrypted (another account, a copied
  registry) reads as no token.
- **Control channel limits.** A Server accepts at most 64 KiB per message
  before the Client is admitted and 1 MiB after (was 16 MiB throughout); a
  trickled message no longer costs time that grows with its length; a Client
  that stops reading is let go after 30 s instead of blocking the Server; an
  address refused by `--allow-from` is logged once in full, then counted
  once a minute. A Client keeps at most 8 MiB of a Server's iperf3 result per
  case (a larger one reads as not recorded, never as 0) and cleans the
  Server's version text. The phone Server (Dart) follows, and also caps and
  pauses its receive buffer.
- **The elevated app trusts less of what other programs can write.** Frozen
  builds ignore the template and baseline folder overrides; a stored report
  logo is re-encoded on every read; `Photos\` and `Template\` folders (and
  files in them) that are junctions or links are skipped; an imported
  profile's network-share or device report folder is cleared with a reason;
  the handover pack and the template library write to unpredictable
  temporary names; the updater drops credential headers on a redirect to
  another host.
- **Portable copy notice.** A copy running from a folder that programs
  without administrator rights can change shows a one-time notice steering
  to the installer (the updater still uses the zip). The Download page labels
  the zip "portable".
- **Cloud.** Only a campaign's creator or a workspace owner can rename it or
  change its plan through an upload (others' runs are still stored); each
  stored run's data is checked against its saved `.json` file, and the portal
  flags a mismatch; a file already in storage counts as stored only when its
  uploader or the server's own hash check vouches for it; the desktop reads
  each outbox file through one checked handle; invite mail has per-account
  and per-workspace daily caps and defangs links in workspace names; a share
  link's token is sent in the request body; member names are cleaned on the
  server; member changes check the caller's role before taking a lock.
- **Build and site.** The fping source and every bundled tool binary are
  checked against committed hashes, and the build refuses Python older than
  3.12.4; the Portal workflows install Flutter from a hash-checked download
  instead of a third-party action; deploys run only from `main`, and
  workflow checkouts keep no credentials; the website sends a
  Content-Security-Policy; the public export checks its destination's real
  path and remote and scans for more secret formats.
- **Found by the release review (whole-app security pass).**
  - A Server no longer trusts the numbers a Client sends: an absurd sweep size
    used to overflow the Windows Server's countdown and show an error dialog
    every quarter second. A rogue Server's oversized or deeply nested iperf3
    result now costs only that case's counts (read as not recorded), never the
    sweep or the saved reports. The Client reads the Server's first reply under
    a 1 MiB limit, and the phone Server stops iperf on any error.
  - The elevated app no longer passes .NET profiler settings from the user's
    environment to PowerShell, finds the AppData folder through Windows rather
    than an environment variable, and refuses its data, log and cache folders
    (and a report's image folder) when any part of the path is a link. The
    handover pack reads each file through one checked handle; the update helper
    runs its tools by full System32 path; the "skip update check" and "skip
    host probe" switches only work in development builds.
  - Cloud uploads only send report files, never a file with several hard
    links, and an outbox note that can't be checked right now is kept instead
    of set aside. Report names drop the invisible characters the cloud refuses.
  - The public share page shows when a run's results and its stored file
    disagree, and such a run can't be shared. A stored file's name must match
    its type, so a share link can't hand out a program labelled as a report.
    The run page's warning no longer tells you to trust the file.
  - The installer always installs under Program Files (a custom folder could
    be writable by every user of the PC); deploys never upload links; the CI
    workflow declares read-only permissions.
  - Clearer messages: when "Server is the Linux agent" is off and the agent asks
    for its token, the error says so; a saved token that can't be read on this
    Windows account says that, and is never replaced behind your back; loading a
    profile that turns the switch off says the token won't be used.
  - The report's authentication line now reads "The Server proved it holds
    the shared agent token": the token is shared by every Client laptop. Once
    a token has been stored encrypted, a plain-text token placed in the
    registry is refused, never used. A Server reuses its laptop details for
    60 s, so repeated connections no longer start probe after probe, and a
    count of refused connections states its real time window.
- **Development:** GitHub Actions updated (checkout 7.0.1, setup-python
  7.1.0, upload-artifact 7.0.2, download-artifact 8.0.2, Supabase CLI setup
  3.2.0).

## [2.6.1] - 2026-11-22

Three follow-ups from the 2.6.0 security review. Reports, sidecars (schema 13)
and the control channel's messages are unchanged.

### Security

- **The Linux agent is checked against a hash built into the app.** The
  set-up script used to check the downloaded `linkproven-server-<ver>.pyz`
  only against a `.sha256` file from the same release. A published release
  can no longer be changed, but a release still being prepared, or a test
  build ahead of the public release, had nothing else to go on. Each build
  of LinkProven now carries the agent's SHA-256 itself (the archive is built
  reproducibly), and both the pasted commands and the set-up script check
  against it. The release's `.sha256` is no longer downloaded, and a build
  without the hash refuses to write the agent set-up rather than fall back. The
  Help page, the Linux set-up dialog and the set-up step's description say
  so. The agent archive is now stored uncompressed (about 400 KB), so every
  Python builds exactly the same bytes, and a LinkProven build that lacks
  the hash fails its own release self-test.
- **A Server's laptop details can no longer break a Word or Excel save.** A
  control character in a Server's hostname, driver or adapter text (for
  example `SRV` followed by a `0x01` byte) made the Word and Excel reports
  fail, and re-issuing failed too. These details are now cleaned of
  characters Word and Excel refuse, and capped in length and number,
  wherever they come in: from the Server, from this laptop's own adapter
  query, and when an older saved run is read again. A saved `.json` is never
  rewritten. A number too large to be real (such as `1e999`) in a saved
  run's laptop details now costs that one field instead of the whole record.
- **No text can break a Word or Excel report any more.** Behind that fix,
  every Word and Excel writer now removes the characters those formats
  refuse from whatever it is given (run details, names, notes, any field),
  so one stray control character no longer costs the whole document. The
  saved `.json`, CSV and text report keep the text as recorded.
- **Development:** Dependabot proposes GitHub Action updates weekly as one
  grouped pull request. (GitHub's "require actions pinned to a full SHA"
  setting was tried and turned off again: a pinned third-party action that
  uses another action by tag fails under it. Our own workflows stay pinned,
  checked by a test.)

## [2.6.0] - 2026-11-22

The Linux agent now refuses to start with a token but no Client address,
and this release closes the findings of a whole-app security review. Reports,
sidecars (schema 13) and the control channel's messages are unchanged.

### Security

- **An agent with a token needs `--allow-from` to start.** 2.5.2 only
  warned; the agent now prints what to add and exits with status 2.
  `--check` still prints its whole report, with the reason under `errors`
  (replacing 2.5.2's `warnings`), and exits 2. An agent started by hand
  with a token needs `--allow-from <Client IP>` (repeat it for more than
  one Client). An agent installed by an earlier set-up script keeps running
  that earlier version, which still serves and only warns; the set-up
  script for 2.6.0 already requires the Client address with a token, so
  re-running it gives an agent that starts. There is no opt-out flag.
- **`--token-file ""` no longer turns the token off.** An explicitly empty
  path used to start the agent without a token; it is now refused like any
  other unreadable token file.
- **A number like `Infinity` from the other end no longer leaves iperf3
  running.** A Client that sent `Infinity` or `1e400` where a case number
  belonged made the Server stop the session with a raw error and left its
  `iperf3 -s` (running as Administrator) listening on port 5201, so the next
  Client's first case failed. `NaN` and `Infinity` are now refused as
  invalid messages, a number too large to use reads as missing, and a case
  that fails for any reason always stops its iperf3. The Client reads a
  Server's numbers the same way.
- **The Administrator copy ignores more of the user's environment.**
  LinkProven runs elevated, but Windows builds that copy's environment from
  the signed-in user's, which any program the user runs can change. As 2.3.9
  did for Qt's variables, the installed app now ignores `OPENSSL_CONF` (and
  OpenSSL's engine and module folders), `SSL_CERT_FILE` / `SSL_CERT_DIR`,
  `MATPLOTLIBRC` and `CYGWIN`, and sets `SystemRoot`, `windir` and `ComSpec`
  from Windows itself. Report charts never use TeX, whatever a
  `matplotlibrc` says. Proxy settings still apply.
- **Releases can no longer be changed once published.** The public
  repository now has GitHub's immutable releases switched on, so a published
  version's files (and the `.sha256` files the updater and the Linux setup
  script check them against) and its tag cannot be replaced afterwards.
- **Cloud storage is capped per account, in bytes.** Each workspace already
  had a 5 GB limit, but one account can own 21 workspaces. An account's
  uploads may now keep 10 GB in all, and its saves may add 256 MB of run
  data to the database a day. Over a limit, an upload waits in the outbox
  and is sent later, as for the other limits.

### Changed

- **A refused agent stays stopped instead of retrying.** The agent's
  systemd unit now has `RestartPreventExitStatus=2`, so systemd leaves a
  refused agent stopped (`systemctl status linkproven-server` shows why)
  rather than restarting it every 2 s; a crash still restarts it. The same
  holds for every other start-up configuration error (a bad address, no
  iperf3, an unreadable token): fix it, then `sudo systemctl restart
  linkproven-server`.
- **Clearer agent start-up messages.** A missing Python package now names
  the exact Python and `pip` that run the agent (the set-up script's own
  `/opt/linkproven-server`; a plain `pip` installs somewhere it never looks),
  and an incomplete download says so instead of asking for a package. The
  set-up block's log command is `sudo journalctl`, which also works for a
  user outside the journal group.

## [2.5.2] - 2026-11-22

The Linux agent's token now always comes with the Client address. Reports,
sidecars (schema 13) and the control channel's messages are unchanged.

### Security

- **A token needs the Client address.** The agent token stops another
  machine running a test, but an agent with a token and no Client address
  (`--allow-from`) still let any device that could reach port 5202 keep it
  busy by connecting over and over. The Linux server set-up now asks for the Client address
  whenever *Require a token* is ticked, and builds no script without it.
- **An agent started that way says so.** An agent with a token and no
  `--allow-from` (started by hand, or set up by an earlier script with the
  Client address cleared) still runs, but logs a warning at startup and
  lists it under `warnings` in `--check`. A later release will refuse to
  start that way: run the set-up script again with the Client address
  filled in.

### Fixed

- **A refused set-up script no longer leaves a token behind.** On first
  set-up the dialog makes a token; it was saved even when no script could
  be built (an empty Client address, a bad Server address), and every later
  sweep then sent it, so a Server without a token refused them. The token
  is now saved only once the script is built.

## [2.5.1] - 2026-11-21

A Server no longer waits for ever on a Client that connects and then goes
quiet. Reports, sidecars (schema 13) and the control channel's messages are
unchanged; this release also lists two cloud fixes that went live today.

### Security

- **A quiet Client no longer holds the Server.** Anything that could reach the
  Server could connect, say hello and then send nothing, and the Server (on
  Windows, also its test network adapter) stayed taken until someone stopped
  it, so the real Client was told it was busy. Now the Server lets a Client
  go after 3 minutes without a step of the sweep, says so in its window, and
  is free for the next one at once. A real Client is never that quiet: each
  test point is its own connection, and moving the cable between points
  happens with no connection open. The Linux agent does the same. Only real
  steps count: a heartbeat, a repeated sweep start or a malformed case does
  not keep a Client connected. This stops a Client that goes quiet; what
  keeps other devices off the Server is the agent token with `--allow-from`.
- **The Server only runs case lengths the Config page allows (1 s to 1 h).**
  The Client names each case's length, and a case keeps the Server until it
  ends, so a made-up length of years held it just the same; a big enough one
  could also leave a stray iperf3 server running. Such a case is now refused.
- **A Client the Server lets go is told why, when the message reaches it.**
  If it ever happens mid-sweep, the Server window reads it as a sweep cut
  short (with the disconnect sound) rather than as housekeeping, and a
  Client that receives the reason stops at once and shows it.
- **Cloud: one team member can no longer hide another's test point.** In a
  team workspace a session's test point is counted once when its own report
  is also uploaded. Before, any sweep with the same id counted as that
  report, so a member could upload a fake sweep that hid a colleague's FAIL
  from the campaign status, the Dashboard and the campaign trends, and kept
  the real report from ever uploading. Now the two are paired only when the
  same account uploaded both, for the same campaign and test point, and the
  cloud refuses a sweep that reuses a test point id from someone else's
  session. Cloud-only: the desktop app is unchanged.
- **Cloud: only the uploader or a workspace owner can re-save a run.** Saving
  a run again (corrected details, another report format) adds a new version
  in the cloud. Before, any team member could re-upload a colleague's run
  with the technician, customer or serial number edited, and that version
  became the one everyone saw (the results themselves could never change).
  Now the cloud accepts a re-save only from the member who uploaded the run
  or from a workspace owner. Cloud-only: the desktop app is unchanged.

## [2.5.0] - 2026-11-21

Both ends of a Linux agent connection now prove the agent token (ADR 0003).
Only set-ups that use the agent token are affected: without a token the
control channel is exactly as before, byte for byte. Reports, sidecars
(schema 13) and the cloud are unchanged.

### Security

- **The Linux agent proves the token to this laptop.** Before, only the
  laptop proved it, so anything answering on the server's address could run
  the whole sweep and send back made-up Server-side results (loss, NIC
  counters, the server's own details) that went into the report. Now the
  agent proves the token first, and LinkProven stops with its own message
  before a case runs if the proof is wrong or missing. The proof also covers
  the laptop's opening message, so nothing on the way can quietly switch
  off the Server-side evidence a sweep asks for.
- **Every message after the token check is signed.** Each control message
  carries a code made from the token and this connection only. A message
  that was changed, replayed or reordered on the way ends the sweep at once,
  and both ends say it was tampered with (never "connection lost"), so no
  one on the test network can change a result in transit. Results are not
  encrypted.
- **A recorded sign-in to the agent can't be replayed.** The agent used to
  remember used codes only until it restarted, and a fake server could
  collect a fresh code from a laptop and replay it straight away. Each
  connection now has to answer a fresh challenge from the agent, and the
  agent keeps no list to lose.
- **The web portal sends a Content-Security-Policy.** It names everything
  the portal may load: its own files, Flutter's renderer and fonts from
  Google's CDN, and the LinkProven cloud. A script injected from anywhere
  else would not run. It ran in report-only mode on the live portal first;
  a signed-in session logged no violation, so it is now enforced.

### Changed

- **Update the Linux agent together with LinkProven.** Once a token is in
  use, the agent and every laptop that uses it must all be on 2.5.0 or
  later: an older laptop and a 2.5.0 agent refuse each other. There is no
  fallback to the old check, because a fallback would let the old attacks
  back in. After updating, run the Linux server set-up (Setup →
  Server is Linux…) again to update the agent. A laptop with a token saved
  also refuses a Server that can't prove it, including a Windows LinkProven
  Server at the same address: clear the token in that dialog to use one. Both
  cases say so in plain words when you connect.
- The phone app's Server code follows the same rules, ready for when it
  offers a token.

### Fixed

- **The Windows Server never listens on every network.** A Server address
  of `0.0.0.0` (any network) is refused with a message instead of opening
  the control port to the whole LAN, as the Linux agent already did.
- **Error banners and the Multi-Client PDF never treat text as markup.** An
  iperf3 error message containing `<` could stop a Multi-Client PDF from
  saving; the app-wide warning banner now always shows plain text.
- **A malformed number from the Server no longer loses the sweep.** A
  number too long or too large to read in a Server's reply (for example
  `1e999` packets) used to stop the sweep and throw away every finished
  case. Now that reply is treated as a bad message and the cases already
  measured are kept.

## [2.4.2] - 2026-11-21

A build-security patch, plus the cloud's half of 2.4.1's session pairing.
Nothing changes in how the app runs or what its reports say. The sidecar
keeps schema 13.

### Security

- **Every package inside the app is now pinned by its SHA-256 at build
  time.** The release build used to take PyInstaller and every library it
  bundles (Qt, matplotlib, reportlab, ...) from a development environment
  installed without fixed versions. It now builds from its own environment,
  installed only from a list of exact versions and file hashes, from
  ready-made packages (nothing is compiled), and checked for completeness.
  A package that changed on the download server cannot reach a release. The
  pinned list is also checked against known vulnerabilities before every
  release (none found).

### Changed

- **The cloud counts a session's test point once.** The portal's dashboard,
  campaign status and campaign trends now pair each test point of a session
  with that point's own report (the run id 2.4.1 records), so a three-point
  session saved with "Also save each segment as its own report" counts as
  three runs, not four. This is live on the cloud for every app since 2.4.1;
  sessions saved by older versions are counted as before. The app's own
  index of a run now carries each test point's run id the same way.

## [2.4.1] - 2026-11-21

Exact pairing between a test-point session and the reports of its test
points, and the Server's serial number is now opt-in. The control protocol
is unchanged, and the sidecar keeps schema 13 (see below).

### Security

- **A Windows Server no longer sends its serial number to every Client.**
  With cable validation on, a Client asks the Server to describe its laptop
  for the report. The Windows Server has no login, so any device on the test
  network that connected could read the laptop's serial number this way. It
  is now sent only when **Send this laptop's serial number to the Client** is
  ticked on the Server page (off by default). Make, model, network card and
  link state still reach every Client's report. The setting applies to the
  next Client without restarting the listener. The Linux agent and the phone
  Server also withhold the serial, except from a Client that proved their
  agent token.

### Changed

- **A session now records each test point's own run id.** With "Also save
  each segment as its own report" (the default), the session's `.json` lists,
  for every test point, the run id its own report carries. The run history,
  campaign status and cable history use it to count each test point once.
  Before this, the pairing went by campaign, test point and exact start time,
  so a session whose test points had no label counted each one twice, and so
  did a label corrected in one file only. Saving the last test point again
  with **Save report now** stays paired, even with "Also save each segment"
  off. Reports saved before 2.4.1 still pair the old way.
- **"Save report now" after a session files the last test point under its
  own label and cable**, not whatever the Run tab's Test point field held.
- A re-issued report keeps the run ids, and an anonymised copy drops them, as
  it already drops the run's own id.
- The sidecar's `schema_version` stays **13**. The new field is optional, so
  older versions of LinkProven read the new files unchanged. Cloud sync holds
  back a schema newer than 13 until the server is updated, so a new number
  would have held every new run in the outbox. The cloud doesn't use the run
  ids yet, so the portal dashboard still counts a session and its test points
  separately.

### Fixed

- **A damaged session report no longer shifts its test points.** If one
  entry in a session's list of test points couldn't be read, the history
  showed every later test point with the next one's results. Each point is
  now read from its own entry.

## [2.4.0] - 2026-11-20

Local build only; never published. Its changes are described under 2.4.1.

## [2.3.9] - 2026-11-20

A whole-application security and correctness review (not just the latest
changes), plus a dependency audit. The sidecar schema (13) and the control
protocol are unchanged.

### Security

- **The Server window no longer renders text from an unauthenticated
  Client.** A sweep id containing markup was shown as rich text in the
  Server's title; it is now plain text, and a sweep id keeps only letters,
  digits and `._:-`. The phone Server filters it the same way.
- **LinkProven's PowerShell calls load only Windows' own modules.** A module
  placed in the user's Documents folder could otherwise run with
  administrator rights the next time LinkProven read the network adapter.
- **Qt plugin-path settings from the user's environment are ignored** in the
  installed app, so a planted plugin can't load into it.
- **Updates download inside the install folder** (`_update\download`), which
  only administrators can change, instead of the user's AppData folder.
- **Test-only folder settings for photos and campaigns are ignored** in the
  installed app.
- **The team invite email uses nodemailer 10.6.0** (was 7.0.13, which has
  published advisories), and every Edge Function dependency is pinned to an
  exact version.
- **Only workspace owners can delete a campaign or remove a laptop** in the
  cloud workspace. Either delete strips that link from every synced run, so
  it now needs the same role as deleting a run.
- **The portal always uses HTTPS** (HSTS), and its share dialog states that
  the shared PDF and Word reports include IP addresses and computer names.

### Fixed

- **A case is no longer PASS when one of its reference limits could not be
  checked** (for example latency with ICMP blocked). It reads "not checked"
  until every limit that applies could be judged. Jitter and UDP loss limits no
  longer apply to a TCP run.
- **NIC power saving that is on no longer reads "Disabled" on non-English
  Windows.** The readiness check uses the driver's own setting, not the
  translated text, and says it can't tell rather than guessing.
- **Importing a config file that is not UTF-8 shows the import error** instead
  of crashing, and a UTF-8 file saved with a byte-order mark (PowerShell,
  Notepad) imports.
- **A finished update's download is removed at the next start.** Versions
  2.3.8 and older downloaded to `%APPDATA%\LinkProven\update`; LinkProven no
  longer touches that folder, and you can delete it.
- **Closing or switching roles right after a sweep stopped** waits (up to 8
  seconds) for the sweep to finish shutting down.
- **The Detail and per-segment sheets of the Excel report format numbers as the
  Summary sheet does**, so one value no longer reads 10 on one sheet and 10.00
  on another.
- **A save that wrote no report document says what it did write** (data,
  photos or charts) and in which folder.
- **A report with a long name close to Windows' 260-character path limit
  saves** (the temporary file now has a fixed 15-character name instead of the
  report's name plus 13 characters).
- Hint text follows the Light / Dark / Low light theme, and Config's Apply
  button uses the app's button style.

### Internal

- New `tools/audit_dependencies.py` checks every shipped dependency set
  against the OSV vulnerability database (through Google's `osv-scanner` when
  it is installed). It separates what the app ships from developer tools, and
  a failed or partial read counts as "not checked", never as clean. `/finish`
  and `/publish` now run it, and `/finish` adds a periodic whole-repository
  security review.
- Reference verdicts record the judging rules they were made by, so a run
  saved before 2.3.9 keeps its verdict in Analysis and when its report is
  re-issued. Each report type now states which metrics apply to it.
- Help and website screenshots are re-shot. The header's network adapter
  and the Multi-Client core count are now fixed demo values rather than
  this PC's, and two captures of the same code match byte for byte again.

## [2.3.8] - 2026-11-19

The sidecar schema (13) is unchanged, and so is the control protocol: the
Client's FINISH may now carry an optional `stopped: true`. It is sent only to
a 2.3.8 or newer Server; an older one sees the hang-up, as before.

### Fixed

- **A Stop pressed on the Client no longer looks like a lost connection on
  the Server.** The Client now tells the Server it was stopped before it
  hangs up, from the end of the handshake on, between cases or in the middle
  of one, and so does closing the Client mid-run. The Server says "Stopped
  by the Client", drops the unfinished case, ends it in the live view, and
  raises no orange connection banner and no sound. A real drop still raises
  the banner (a pulled cable also plays the disconnect sound). The phone
  Server reports the same stopped finish.
- **The stop is not lost on a Windows Server.** The Client keeps reading
  until the Server has hung up (2 seconds at most) instead of closing at
  once: closing under a message still coming in resets the connection, and
  Windows then throws away the stop it had not read yet.

### Internal

- The control channel writes one message at a time, so the Client's Stop
  (sent from the window) can never split a message the sweep is writing.
- A Server starts each connection's counts from zero.

## [2.3.7] - 2026-11-19

The sidecar schema (13) and the control protocol are unchanged from 2.3.6: a
busy Server still answers HELLO with the ERROR code `busy`, now with a known
reason in its message. The items deferred at the 2.3.6 close-out:

### Changed

- **One owner of the network adapter at a time.** A sweep, a Multi-Client
  run, a screening run, a Setup fix, Reset and an update install now each
  claim the test NIC, and only the one holding it can give it back. Before,
  one tab finishing could clear another's hold: a Client connecting to a
  Server laptop that was running a Multi-Client test released that test's
  lock when it hung up.
- **A busy Server says why.** A Client turned away now hears the reason: a
  Setup fix is changing the Server laptop's network adapter, it is installing
  an update, or it is running its own test. Only LinkProven's own reasons are
  repeated, never text from the other end.
- **Installing an update on a Server no longer waits for a later click.** The
  install takes the network adapter first, so a Client connecting while the
  update prepares is refused with that reason. If a test is already running,
  the downloaded update is kept and Install says what it is waiting for.
- **The Server shows "Client connected" only once the Client has passed the
  handshake.** A silent connection (a port probe) or a refused Client no
  longer shows as connected and then disconnected. The phone Server does the
  same.
- **Filename patterns: only `{date}`, `{time}`, `{tp}`, `{campaign}`,
  `{train}` and `{cable}` are special.** A `:format` or `!conversion` inside
  one is ignored, and `{{` / `}}` are a single `{` / `}` in every pattern (a
  pattern with an unknown token used to keep them doubled).

### Fixed

- **Cloud uploads read the waiting list fresh.** Only the Cloud panel's
  summary line is cached now, so an upload or backfill never works from a
  cached copy of the list (one could be up to 30 s old on a coarse-clock
  disk).
- **Fix all keeps the network adapter until its last fix is done.** It let go
  between fixes, so a Client could connect to the Server in between and the
  remaining fixes failed, leaving the laptop half-fixed.
- **A Setup fix or Reset waits for the laptop readiness fixes.** Either could
  start while those were restarting the network adapter.
- **Restarting the Server listener no longer upsets the new session.** A slow
  old listener's late "disconnected" could end the new session's keep-awake
  hold.

### Internal

- One modal busy loop behind both background helpers, one loop for every
  report document save, and the outbox read says when it skipped a busy note.

## [2.3.6] - 2026-11-19

The sidecar schema and the control protocol are unchanged from 2.3.5. The
items deferred at the 2.3.5 close-out:

### Changed

- **Campaign files keep the names they always had.** 2.3.5 saved a campaign
  called "A - B" as `A-B.json`; 2.3.6 goes back to `A---B.json`, the name every
  version before 2.3.5 used. Any file 2.3.5 wrote is moved back when
  LinkProven starts (unless a file already has that name).

### Fixed

- **Renaming a campaign to a name that only differs in punctuation or case no
  longer deletes it.** "Train #1" renamed to "Train 1" (or "unit 7" to
  "Unit 7") saves to the same file, which the rename then deleted as the old
  one.
- **Updating the Server no longer closes it under a sweep.** Preparing an
  update takes a few seconds, and a Client could start a sweep in that time;
  the app then closed to install. The install now waits: press Install when
  the sweep has finished, and the prepared update starts at once.
- **The Server refuses a sweep while a Setup fix is running on it.** A Client
  that connects while the Server is changing its network adapter is told
  "The Server is busy" and can start again when the fix has finished. It is
  shown as a refusal, not as a connection error, and a soak stops with that
  reason. The other way round, the Server counts as busy from the moment a
  Client connects, so a Setup fix, Reset or update can't start while the two
  laptops are still handshaking.
- **Analysis opens without a pause on a full Reports folder.** Eight or more
  new reports are read in the background; a report saved during the session
  still appears at once. The page no longer says "No reports yet" while they
  load, and opening or closing the demo data doesn't wait for them.
- **The Cloud panel no longer re-reads every queued upload each time it
  repaints**, which it did after every upload.
- **The Analysis Cables list catches up when you come back to the tab.** A
  cable saved while the page was hidden only appeared after the next save.
- **Editing a test point's label on the Plan page saves the campaign once**,
  not twice.
- **A report name with an empty field is built from the pattern itself.** The
  result is unchanged ("Test2-{train}-{tp}" with no train gives "Test2-TP3");
  a value with its own dashes or underscores is never trimmed.

## [2.3.5] - 2026-11-18

The sidecar schema and the control protocol are unchanged from 2.3.4.

### Fixed

- **Numbers no longer wrap in report tables.** The cover's Table-2 printed a
  loss of `0.000` as "0.00" over "0" in the PDF. The cover's Table-2 and the
  cable-validation tables (PDF and Word), and the PDF's other auto-sized
  tables, now give each column at least the width of its longest word.
- **"Use last run" says where an earlier run comes from.** After a restart there
  is no last run, so the button is now greyed out until a sweep finishes, and it
  points at **Load from report…** instead. Setting a baseline is confirmed on
  screen. If the last sweep was recorded as one of the campaign's test points,
  you are asked whether it really was the bench run.
- **An empty field no longer leaves a double separator in a report name.** With
  no train set, `Test2-{train}-{tp}` now gives `Test2-TP3`, not `Test2--TP3`.
- **A campaign name with " - " gets a clean file name.** "A - B" is saved as
  `A-B.json`, not `A---B.json`. Campaigns saved under the old name are still
  found, and two campaigns never share a file.
- **The Plan page no longer overwrites changes made to the campaign file outside
  LinkProven.** It reloads the file when you open the page. If you edit on the
  page after the file has changed, it asks whether to reload the file or
  overwrite it. A file that can't be read leaves the campaign active.
- **Save Options shows the file name a save will use.** When the campaign's
  report template names a pattern, the page says so, and says which pattern wins.

From a whole-app review:

- **Sweeps and sessions**
  - The Server laptop now stays awake for a whole sweep, so it can't fall asleep
    mid-session and read on the Client as a disconnect.
  - The verdict shown between test points now matches the saved session report.
    Before, a link drop could read PASS on screen and FAIL in the report.
  - A case whose iperf3 client never connects no longer waits an extra 10 s, on
    the Server or in Loopback.
  - A Client that vanishes without closing the link no longer holds the Server
    forever.
  - The Server's "Cases received" count no longer counts a retried case twice.
  - A low-battery warning is listed once per session, not once per test point.
- **Saved reports and history**
  - Each test point of a session saved with "Save each test point" now counts as
    one attempt, not two. Before, the Plan page showed "attempt 2" and a retest's
    report named attempts that never happened.
  - A run copied into the Reports folder, or a record edited in place, now
    appears without restarting the app.
  - A save into a newly chosen destination is no longer dropped from the list.
  - Runs that leave the Reports folder also leave the Analysis list.
  - One unreadable record no longer empties the Analysis list.
  - The Analysis export no longer fails at its default settings. Before, it
    tried to write a CSV it can't make.
  - The export now includes only the runs the filter shows, and says when
    "Only runs with failed cases" is on.
  - If one file of an export or a soak summary fails, the rest are still written.
  - Issuing a certificate later no longer makes untouched reports verify as
    altered.
  - A test point retried within a session keeps both verdicts on the cover and
    in its QR code.
  - The Excel "Run info" sheet now states the real number of cases, not "all 20".
- **Numbers**
  - Loss read from iperf3's text output is now worked out from the packet counts.
    Before, it used iperf3's rounded percentage, so a 1.04 % loss could read
    MARGINAL against a 1 % limit.
  - A TCP Multi-Client run no longer shows jitter and loss as 0.000 / 0.00. It
    did not measure them.
  - A case that received nothing is no longer drawn as a clean 0 % cell.
  - NIC error counters that were not recorded now read "not recorded", not
    0 errors in green.
  - Analysis Stats shows sub-0.01 % loss as the reports do. Old records'
    missing values no longer count as "better".
  - The threshold line is hidden when the runs offer different rates at the
    same case number.
  - The Multi-Client load figures for TCP now add up, and UDP payloads above
    1472 B count their IP fragments.
- **Setup, Plan and Multi-Client**
  - Setup fixes, Fix all and Reset now run without freezing the window, and
    refuse to run while a test is running.
  - A Reset whose network restore fails keeps the markers that let the next
    launch retry the restore.
  - A cable pulled during a check, or while the Setup tab was hidden, now
    triggers a re-check.
  - One check that crashes now shows a FAIL row instead of leaving the tab stuck
    on "Running checks…".
  - Firewall rules are now detected, and removed by Reset, on non-English Windows.
  - The Ping summary now reads non-English Windows output.
  - The close-time DHCP revert now undoes an address LinkProven set on an
    override subnet or on a second Ethernet adapter.
  - A blank or repeated test-point label on the Plan page is refused, instead of
    the row being dropped from the saved plan.
  - Check connectivity and a Multi-Client run no longer run at the same time.
  - A Multi-Client run against the test subnet is blocked while Wi-Fi is on that
    subnet, as a sweep is.
  - The Distribution and extra ping destinations are now remembered.
  - A screening that never connected now says "Could not run" instead of "Worth
    a full sweep".
- **Speed**
  - Report charts are drawn once per save instead of three times.
  - The first report of a session no longer freezes while the tool versions are
    read.
  - Anonymised copies, certificates, update installs and queuing past reports
    for upload now run without freezing the window.
  - Closing the app no longer re-reads every record.
  - The Analysis and Save Options pages read the shared Reports index instead of
    walking the folder themselves.
- **Updates, cloud and safety**
  - An update that finishes downloading during a sweep now waits for you to
    press "Install now", instead of closing the app mid-run.
  - The update check can no longer get stuck on "Checking for updates…".
  - Sign-in no longer refreshes on every call on a laptop whose clock is wrong.
  - Google and Apple sign-in buttons are asked for again if the first try was
    offline.
  - A stray keystroke in the agent token field no longer replaces the saved
    token. A typed change is confirmed first.
  - The Config page opens folders through the pinned Explorer.

From the /finish review:

- The NIC counters table no longer reads green when a case recorded no
  counters at all. When some cases did not record an error counter but others
  counted errors, it shows "≥ N" and fails, as criterion 4 does.
- A user Stop on the Server no longer reads as a Client disconnect, with no
  banner and no disconnect sound.
- The Linux agent now notices a vanished Client within about 40 s, as the
  Windows Server does, instead of after the 2-hour system default.
- A campaign named with " - " keeps its own file when that file is renamed or
  broken outside LinkProven. Renaming a campaign in its file to another
  campaign's name no longer overwrites that campaign: the name is kept.
- A fix or Reset started on the Server is refused if a Client starts a sweep
  while its confirmation is open.
- Closing the app while a fix, a save or an update is being prepared no longer
  risks a crash: the work finishes first.

## [2.3.4] - 2026-11-08

Reports, records, the sidecar schema and the control protocol are unchanged from
2.3.3.

### Fixed

- **A run's `.json` record and a soak summary are written more safely.** The app
  writes each one through the file it just created, and never opens that file
  again by name, so nothing can swap it in between. LinkProven runs as
  administrator, which makes this matter.
- **A session certificate that can't be written is named cleanly.** When the run
  has no test point, the message no longer starts with a stray space.
- **Leftovers are logged.** If a temporary file can't be deleted after a failed
  report write, the log names it so it can be removed by hand. A failed
  anonymised copy now records its full error in the log too.

## [2.3.3] - 2026-11-02

Reports, records, the sidecar schema and the control protocol are unchanged from
2.3.2.

### Fixed

- **One report that can't be written no longer stops the rest.** A sweep or
  session used to stop at the first document that failed, losing every format
  after it. Now the others are still written, and the screens say what saved and
  what didn't.
- **A partly saved run still uploads.** What saved reaches the portal, and saving
  the run again later can add a missing document. When only the `.json` record
  survives, the screens now say no report document was saved, instead of "Saved 1
  file(s)". When nothing survives, they still say "Not saved".
- **A Multi-Client run keeps what it can.** The `.json` used to be written last,
  so one failed document lost the measurement itself. Now a failed document or a
  failed `.json` costs that file only.
- **A hands-free Multi-Client run isn't held by a partial save.** It shows a
  warning with Open folder instead of a dialog waiting to be dismissed.
- **A session keeps going past a failure.** With "one report per test point" on,
  each test point is still saved if another test point or the session report
  fails, and the message names what failed. One test point's certificate failing
  no longer costs the certificates after it.
- **A half-written file never takes a report's name.** Each file is written under
  a temporary name and renamed once finished, so a failed Word or Excel report
  can't be left in the folder or listed as saved.
- **No room in the temp folder no longer loses the whole report.** Documents with
  no figures to draw still save, and the run still uploads.
- **Runs with photos name the right folder.** Messages, Open folder and the soak
  summary's Report column pointed at the run's `Photos` subfolder. This older bug
  was also in 2.3.2.
- **An incomplete anonymised copy says so** after its warning, instead of
  announcing that the copy was written.
- **A soak round with a missing document** reads "PASS (report incomplete: ...)"
  in the summary, so it can't be taken for a problem with the test.
- **Long paths and errors stay on the finish sheet.** Very long errors are also
  cut short on screen; the whole text is in the app log.

## [2.3.2] - 2026-11-02

Fixes saving reports in the installed app. Update if you use 1.2.0 or later.
Reports, records, the sidecar schema and the control protocol are unchanged from
2.3.0.

### Fixed

- **The installed app can save reports again.** In every packaged build from
  1.2.0 to 2.3.0, saving a sweep or session with "Integrity QR + hash on the
  cover" on (the default) and Word or PDF ticked ended in "Not saved: No module
  named 'reportlab.graphics.barcode.code128'". Only the `.json` record was
  written, so no documents appeared and nothing uploaded. Multi-Client reports
  and Analysis exports were not affected.

### Changed

- **Every build now has to prove it can save.** The build runs the packaged app
  with `--self-test-save`, which runs the real save code on made-up data: sweep,
  session, Multi-Client, anonymised copy, soak summary and an Analysis comparison
  with its charts. It also looks inside the files for the QR, the logo, the Inter
  font and placeholder charts. A bundle that fails is moved aside, so it can't be
  zipped for the updater.

## [2.3.1] - 2026-11-02

Local build only; never published. The save fix and the first version of the
build check, both described under 2.3.2.

## [2.3.0] - 2026-10-29

History index. Scope: `plan.md` "v2.3.0 History index". Reports, records,
the sidecar schema and the control protocol are unchanged from 2.2.0.

### Changed

- **The app reads your saved reports once, in the background.** The Plan
  page, Analysis → Cables, the Cable ID suggestions, a retest's earlier
  attempts, the session timeline, the summary sheet's "Next" and the
  handover pack now share one index of the Reports folder. It re-reads only
  reports that changed and does that off the window's thread, so a big
  Reports folder (or one on a network share) no longer stalls a page.
- **A run you just saved counts at once.** The save hands its record to the
  index directly, so starting the next run, "Next" and the session timeline
  no longer re-read the folder first.
- **The Plan page says "Reading the saved reports…"** until the first read
  after launch lands, instead of showing every test point as not run; if
  the reports can't be read, Plan and Analysis say so.
- **Analysis → Runs follows the same index** and its "newest" rule, and
  shows a report again when its record is re-saved.

### Fixed

- **Renaming a campaign no longer loses its status.** The Plan page matched
  saved runs to a campaign by name only; it now uses the campaign's id when
  the run has one, as cable history and the handover pack already did.
- **Re-saving an old run no longer makes it the newest result.** Status
  picked the newest *file*; every page now orders runs by when they started
  (the file time only for a record that has no start time), so an old FAIL
  saved again can't hide the PASS that came after it.
- **An anonymised copy no longer counts as a test point's result** on the
  Plan page (history and the handover pack already skipped it).
- The Cable ID suggestions now read each report through the same size cap
  as every other record reader.
- **One damaged report can no longer blank the Plan page, Cables and the
  suggestions.** A record with an impossible packet count or file date is
  now read (or listed as unreadable) on its own, and the rest still show.
- **A Reports folder on a network share that drops for a moment** keeps
  what the app already knew instead of showing every test point as not run.
- **The handover pack lists why a record was left out** (for example "not
  JSON" or "access denied"), and leaves out a run folder that is a link to
  somewhere else.
- A record that couldn't be read once (a sharing lock, say) is read again
  the next time a pack is built.
- A record saved twice before run ids existed now counts once, and start
  times written with a time zone are compared in local time.
- **A handover pack built while the Reports folder can't be read** says so
  in its README.

## [2.2.0] - 2026-10-29

Accounts. Scope: `plan.md` "v2.2.0 Accounts"; decision: ADR 0002. Reports,
records and the control protocol are unchanged from 2.1.0. This release
changes how you sign in to your LinkProven account, in the app and on the
portal.

### Added

- **Sign in with your email and a password**, in the Windows app (Save
  Options → Cloud sync) and on the portal. No more waiting for a code every
  time.
- **Create an account** on the portal: your name, email and a password (at
  least 10 characters), then the 6-digit code we email you. In the app,
  **Create account…** opens that page.
- **Forgot password?** emails a 6-digit code to set a new one. If you signed
  in with emailed codes before, use it once to set your first password.
- **Continue with Google / Continue with Apple** on the portal and in the
  app. Google's sign-in screen names LinkProven (brand verified).
- **Your name** shows on the Account page (edit it there) and next to your
  email in team member lists. **Change password** is on the Account page.
- **Changing your password from a session older than a day asks for a code**
  we email you first, so a borrowed or forgotten session cannot quietly set a
  new password.

### Changed

- Every LinkProven email now carries a code to type and **no link**. Company
  mail systems (Microsoft Safe Links, Cisco) open links before you do, which
  used up one-time links. A work address can hold mail from a new sender for
  a few minutes: the portal says so, and Help says what to ask IT.
- Deleting your account after more than 10 minutes signed in asks for your
  password. An account without one gets an emailed code instead.
- Passwords that have appeared in a data breach are refused, with a message
  that says so.
- Changing your password signs you out everywhere else, the Windows app
  included: sign in there again with the new password. The portal says so.
- The Google and Apple buttons follow what your account's server offers, so
  they appear or go without a new app version.

### Fixed

- **Continue with Google / Apple in the Windows app** now opens your browser.
  Windows dropped the sign-in address, so these buttons never worked before.
- A Google or Apple sign-in you cancelled can no longer sign you in a moment
  later.
- The portal says "Could not reach LinkProven" when you are offline, instead
  of showing a technical error.
- Leaving or reloading the portal halfway through a password reset no longer
  leaves you signed in without a new password.
- A deleted account trying to sign in is told it was deleted, and how to undo
  it within 30 days.

## [2.1.0] - 2026-10-28

Portal hardening. Scope: `plan.md` "v2.1.0 Portal hardening". The Windows
app is unchanged from 2.0.0: same reports, records and control protocol. This
release is about your LinkProven account and the portal at
`app.linkproven.com`.

### Added

- **Delete your account yourself** (portal → Account → Delete account). You
  confirm with your email address. If you signed in more than 10 minutes
  ago, you also confirm with a fresh sign-in code.
  - Right away, your account closes and you are signed out everywhere, the
    desktop app included. You leave every team that has other members, and
    your share links stop working.
  - 30 days later, your personal workspace (runs, report files, laptops) and
    any team where you are the only member are erased for good.
  - Runs you uploaded to a team stay with that team. Within the 30 days,
    support@linkproven.com can undo it.
  - While you are a team's only owner and others still belong to it,
    deletion waits until you make someone else owner.
- **Team invites are emailed** to the invitee, from
  `invites@linkproven.com`. **Email again** resends one. If the email cannot
  go, the portal tells you what to ask them instead.
- **All share links in one place:** a workspace's owners see every live link
  in it (which run, who made it, when it expires) and can revoke any of them.

### Changed

- **A team always keeps an owner**, whatever removes a member.
- **The server's file checks no longer stall** on a file that cannot be
  read. It waits behind the others, so every other file still gets checked.

### Security

- **Invite emails cannot be used to send spam or phishing.** The subject and
  every sentence are fixed. The team name appears only quoted and cleaned, and
  the only link is the portal's. Sends are limited per address, per team, per
  user and per day.
- **A closing account cannot create anything** (teams, invites, memberships,
  share links) that would outlive it. Only accounts that were actually closed
  are ever erased.

## [2.0.0] - 2026-10-28

Portal. Scope: `plan.md` "v2.0.0 Portal". Reports, sidecars and the control
protocol are unchanged from 1.7.0. This build connects to the hosted
LinkProven service (Supabase, Frankfurt, EU): nothing leaves the laptop until
you sign in and turn uploads on.

### Added

- **The LinkProven portal** at `app.linkproven.com`: sign in with an emailed
  code, then see every synced run.
  - **Dashboard:** pass rate, open FAIL / REPEAT test points, latest runs and
    your laptops.
  - **Reports:** filtered lists whose filters are links, and each run's
    judgement, results and report files.
  - **Campaigns:** how far each campaign has got, point by point.
  - **Devices:** rename or remove your laptops.
  - **Compare and trends:** two to four sweeps side by side, and how each test
    point holds up over a campaign.
  - **Export:** a ZIP of any filtered set, with a `manifest.csv` that checks
    every file's SHA-256.
  - **Share links:** one run for anyone with the link, up to 30 days,
    revocable.
  - **Team workspaces:** invite people by email (they accept or decline),
    give them roles, and see who is in.
- **The server checks every stored report file.** It re-hashes the file and
  shows "verified by the server", or "DOES NOT MATCH" in red, beside the hash
  the laptop reported.
- **Upload existing reports** (Save Options → Cloud sync): counts the runs
  saved before uploads were on, says how many are not in your account yet,
  and uploads them only when you say so.
- **Upload to:** choose which of your team workspaces this laptop's reports
  go to.

### Changed

- **Re-saves no longer re-send stored files.** The uploader asks first and
  sends only files the account does not have yet, which saves the field
  link on every re-save.
- **The privacy policy** now says what cloud sync and the portal store, where
  (the EU, Frankfurt) and for how long.
- **The server reads current records.** It now accepts records from 1.2.0
  and later (record schema 13) plus screening runs and soak summaries. Before
  this, such runs would have waited in the outbox for ever.
- **Uploads that hit an upload limit wait and retry.** They are no longer
  marked failed.

### Security

- **Uploads are limited** per user, per workspace and per day, on stored
  bytes and on re-saves.
- **Nobody joins a team without accepting.** An invite reaches only the
  verified email it was sent to.
- **Share links** are stored only as hashes. They never show the laptops,
  the addresses or the raw tool output, and they stop working when their
  maker leaves the workspace.

## [1.7.0] - 2026-10-27

Reach. Scope: `plan.md` "v1.7.0 Reach". Reports, sidecars and the control
protocol are unchanged from 1.6.0.

### Added

- **Command palette (Ctrl+K).** A search box over every page, the run
  actions (Run, Stop, Save, witness view, screening, soak, Linux server
  setup, Analysis demo), your saved profiles, your recent reports, the
  theme / density / touch / role / sound settings and every Help section.
  Type a few letters of each word (*last rep*, *role cl*) or the initials
  (*lr*), then press Enter. With nothing typed, the commands you used last
  come first. Each command does exactly what its button does, so a profile
  still waits for *Apply*, Stop still asks first and the role can't change
  mid-sweep. A command that can't run right now is greyed out and says why.
- **Touch mode** (Setup → Appearance → *Touch*: Auto / On / Off). It gives
  44-pixel buttons, inputs and table rows, taller rail items, bigger check
  boxes, wider scroll bars, flick scrolling, and a swipe between the
  Single-Client tabs (Live log / Results / Charts / Validation) and the
  Analysis chart tabs (on a chart, swipe on the tab row). Press and hold anything for its tooltip, and tap a chart
  cell for its readout. *Auto*, the default, turns it on only when Windows
  reports a built-in touch screen held as a tablet on a tablet or 2-in-1, and
  off again in laptop posture; a touch-screen laptop that doesn't fold stays
  as it is. While it is on, it overrides *Density*.

### Security

- Folders and files LinkProven opens for you (report folders, the log and
  user-data folders, the licence notices) now go to Windows Explorer, which
  opens them as you. Before, they were opened by LinkProven itself, which
  runs as administrator, so a file planted in a writable reports folder could
  have run with those rights. A saved report folder that turns out to be a
  file is ignored.

## [1.6.0] - 2026-10-27

Test types. Scope: `plan.md` "v1.6.0 Test types". A UDP sweep with no DSCP
gives the same documents as 1.5.0.

### Added

- **TCP retransmits, round trip and congestion window.** A TCP sweep now
  records, for every case and every second, how many segments the Client
  laptop had to send again, TCP's own round trip and the congestion window
  (per case, the largest). Windows keeps these per connection and LinkProven reads them while
  the case runs (the bundled iperf3 cannot report them on Windows). Reports
  show *Retransmits* and *TCP RTT* in place of jitter and loss, the workbook
  gains a *TCP* sheet, and the CSV gains `tcp_*` columns. A case whose
  numbers could not be read says *not recorded*, never zero.
- **DSCP marking** (Config → *DSCP marking*: EF 46, AF41 34, CS6 48, CS0 0 or
  any value 0-63). For the sweep, LinkProven adds a temporary Windows QoS
  policy that marks the Client's test traffic and pings, and removes it when
  the sweep ends (it cannot outlive a restart either). During the first case
  it captures its own iperf3 packets with `pktmon` and the report says
  whether the marking was **verified leaving this laptop**, **not marked**, or
  **not checked** (the pings are marked too, but not checked). If you are
  running your own `pktmon` capture, it is left alone and the report says
  *not checked*.
- **Replay a run** (Analysis → right-click a run → *Replay this run…*): loads
  the run's exact plan, protocol, DSCP, ping settings, cable validation,
  reference, case subset and baseline, after listing every setting that
  changes. This laptop's network settings stay. *Undo replay* on
  Single-Client brings your settings back, and the next sweep's reports say
  *Replay of …* if the settings were not changed in between.

### Changed

- The Validation grid and verdict line judge with the same code and inputs
  as the sweep itself, so there is one way a case is judged, not two.
- A TCP run's jitter and loss read *—* (not measured) in every report and in
  Analysis, including runs saved before 1.6.0. They used to read 0.000, like
  a perfect UDP run.
- Analysis no longer compares a UDP run with a TCP run case by case.
- Records are schema 13 (additive: `tcp`, `dscp`, `replay_of`, each only when
  set).

## [1.5.0] - 2026-10-26

Hardening: the seven items the v1.4.0 review set aside. Scope: `plan.md`
"v1.5.0 Hardening". A normal sweep's documents are unchanged from 1.4.0.

### Added

- **Linux agent token** (Setup → *Server is Linux…* → *Require a token*, on
  by default): the agent refuses any Client that cannot prove this laptop's
  token. The token itself never crosses the network: the Client proves it
  with a one-time code. It keeps other laptops out; it is not a defence
  against someone tapping the test cable. It lives in this laptop's settings,
  never in a profile or report; *Copy* it to a second Client laptop.
- With a **Client address** set, the Linux agent serves that address only
  and refuses every other one (checked by the agent itself, so it holds with
  the firewall off), and its firewall rule admits only it. Tokens are at
  least 32 characters.
- A screening run or a soak round **says so on the Server** page and its
  witness view; a screen ends there with *Looks clean* / *Worth a full sweep*.

### Changed

- **The Linux agent's Python packages are pinned.** The setup installs exact
  versions with every wheel's SHA-256 (`pip install --require-hashes
  --only-binary :all:`), from a list inside the checksum-verified agent, so
  the server never takes whatever the package index serves that day.
- **One judgement per case.** The Validation grid and its verdict line now
  draw the judgement the sweep itself makes as each case finishes, against
  the bench baseline that was active when the run started (the one the saved
  report uses), instead of judging again against the live baseline.
- **The soak summary is written after every round**, not only at the end, so
  a power cut or a killed app overnight still leaves the rounds so far
  (marked *still running when written*). The finished summary replaces it.

### Fixed

- A Linux agent token refusal no longer reads as a "Server connection error";
  a soak it ends says the Server refused the token.
- Re-running the Linux server set-up now restarts the agent, so a new token
  or Client address takes effect at once.
- Clearing the token field no longer replaces the saved token, and *Paste*
  replaces it instead of appending.
- A failed package install in the pasted set-up no longer leaves an agent
  that restarts in a loop.
- A soak whose summary could not be written for a round no longer starts a
  second summary folder.
- Unsubscribing from the network-card poller now waits for a reading still
  being delivered, so a sampler or link watch never receives one after it
  stopped.

## [1.4.0] - 2026-10-26

Operations. Scope: `plan.md` "v1.4.0 Operations".

### Added

- **Live mirror on the Server laptop.** The Server page now shows the
  Client's sweep as it runs: the case matrix, the timeline and the running
  verdict. The Client sends this as optional extras on messages it already
  sends, so an older Server simply ignores them. With an older Client the
  Server colours each case from its own receive counts and says the verdict
  comes from the Client.
- **Witness view** (F11, or *More* on Single-Client and the button on the
  Server page): the run full window in large type, so a witness standing a
  few metres away can follow it. Esc closes it.
- **2-minute screening** (Single-Client → *More* → *Screen (2 min)*): four short
  cases (200 B and 1300 B at 50 and 90 Mb/s, 15 s each) to triage a cable
  before a full sweep. It never gives PASS or FAIL, only *Looks clean* or
  *Worth a full sweep*, and every report it saves says SCREENING. Analysis,
  baselines, campaign status and cable history never count it.
- **Soak runs** (Single-Client → *More* → *Soak…*): repeat the ticked cases
  every N minutes for H hours, or from a set time. Each round saves its own
  report, and a soak summary lists the verdict per round plus the worst case
  and when it happened. A disconnect or Stop ends the soak, and the summary
  still saves.
- The laptop no longer goes to sleep while a sweep, a screening or a soak
  is running.
- **Set up a Linux server** (Setup → *Server is Linux…*, Client role): one
  script for Debian/Ubuntu, RHEL, SUSE, Alpine or Arch that installs iperf3,
  opens the firewall and runs it as a service that survives a reboot.
  Optionally it installs the **LinkProven server agent**, so a Linux Server
  answers Single-Client sweeps and gives Server-side evidence. Anything the
  agent can't read is reported as not recorded. The agent is downloaded from
  the release and checked against its SHA-256 before it is installed.
- **Status chips that act:** click Role to change it, Link for the laptop
  readiness checks, or Target to ping it.
- **Getting started checklist** on Setup: choose a role, set the IP, laptop
  readiness, ping the other laptop, run a first sweep. Each step ticks
  itself and has a *Go* button. Hide it once you are done; a factory reset
  brings it back.
- **Empty pages say what goes there:** Analysis with no saved sweeps offers
  *Run a sweep* and *Open demo data* (three demo sweeps, shown read-only),
  the Results tab says what fills it, Multi-Client with no server offers to
  set one up, and an empty Cables list says where Cable IDs come from.
- **Low light theme** (Setup → Appearance) for dark depots and night shifts:
  dim surfaces and amber accents. Verdict colours and the dark charts are
  unchanged.
- **Compact density** (Setup → Appearance) tightens rows and padding, so the
  whole 20-case table fits on a 1366×768 screen at 125 %.
- **Pin the rail** to keep it icon-only on a wide window.
- The app now remembers the Single-Client and Analysis splitters, the last
  Results and Analysis tabs, and which runs were ticked in Analysis.
- Test points can name the car each end sits in (**From car** / **To car**
  on the Plan page and in the CSV). The train map uses them before guessing
  from the From / To text.

### Changed

- One poller per network adapter now serves the link-flap watcher, the
  disconnect monitor and the per-second card counters. Before, three threads
  polled the same card during every case.
- The Validation grid, the timeline and the Server mirror all judge cases
  with the same code, so they can never disagree.

### Fixed

- The end-of-run summary could crash on the "ask to save" path when cable
  validation was off and no reference was armed.
- On Multi-Client, a long server-command block (the new 21-line service
  install) was squeezed behind a scrollbar under the theme.
- Closing the app (or the screening window) while a screening ran could
  leave its test running in the background and the laptop kept awake.
- Closing the app during a soak now still writes the soak summary. A soak
  round you stop is no longer auto-saved, and a round whose report failed
  to save says so in every summary format.
- The Server's live view and witness view no longer show the previous
  sweep's colours on cases that haven't run yet.
- An older Client's UDP case in which the Server counted no datagrams no
  longer shows as a clean case.
- Saving a chart while demo data is shown now goes to your reports folder,
  not the demo's temporary copy, and that copy is removed when you close
  the app.
- The Getting started checklist showed empty for its first two seconds.

### Security

- The Linux server agent refuses to listen on every interface (0.0.0.0) or
  a multicast address. Its control channel has no login, so it must sit on
  the test link's own address.
- In the hand-pasted agent commands, a checksum mismatch now also removes
  any older copy of the agent, so the service has nothing to start.
- Text from the peer (the sweep id) is cleaned before it reaches the
  agent's log.

## [1.3.0] - 2026-10-25

Insight visuals. Scope: `plan.md` "v1.3.0 Insight visuals".

### Added

- Each case now keeps its ping round trip for every second, so a latency
  spike can be placed in time. With cable validation on, both laptops' card
  counters are also read once a second through each case (an older Server
  just doesn't send its half).
- **Insight charts on Single-Client → Results**, filled case by case, with a
  "Show" picker for the whole run or one case:
  - **Where the packets went:** datagrams sent → out of the Client card →
    into the Server card → received, each loss branching off where it
    happened (on the cable, or inside the receiving laptop).
  - **Delivered vs offered:** every case against the ideal line, with cases
    over the link's capacity ringed.
  - **Seconds by datagrams lost:** tells a burst (a laptop) from loss
    spread across the case (the cable).
  - **Jitter per second, by payload:** one curve per packet size.
  - **Ping round trip per second:** a heat strip of cases × seconds.
  - **Card counters per second:** packets, errors and discards for both
    laptops across the sweep.
- **Session chart** above the case matrix in continuous mode: warm-up, each
  test point and its retries to scale, the campaign's remaining points, and
  the time to the end of the plan.
- **Live link pulse:** on the Validation tab the link diagram flows at the
  rate the Client is sending while a case runs, grey until a case's loss is
  counted and then coloured by the loss so far. It rests between cases and
  stays still when Windows' "Show animations" is off.
- **Train map** on the Plan page: set the cars (front to back) and every
  test point is drawn where its ends are, coloured by its latest verdict.
  Double-click a point to start it.
- **Loss fingerprints:** a tiny payload × bandwidth grid beside each run in
  Analysis and each attempt in a cable's history.
- **Insight charts in Word/PDF** (Save Options, off by default): the Word and
  PDF reports gain the same charts after the case matrix, plus a session's
  timeline. Each appears only when its data exists. Text, Excel and CSV
  reports don't change, and with the option off every document is exactly
  as 1.2.0 wrote it. The `.json` record notes the choice, so an anonymised
  copy made from it draws the same charts.
- Help: "Reading the insight charts" (Single-Client), the train map (Plan),
  loss fingerprints (Analysis) and the new Save Options switch.

### Changed

- The `.json` record is now schema 11. The new per-second keys appear only
  when a run recorded them, so older readers see the cases they already
  knew.

### Fixed

- The live link pulse starts neutral (grey) until a case's loss has been
  counted, instead of reading as "nothing lost" before there is any count.

### Security

- Per-second data read from saved records, campaign files or the Server is
  size-capped, so a malformed or oversized file can't freeze the app.

## [1.2.0] - 2026-10-25

Evidence & history. Scope: `plan.md` "v1.2.0 Evidence & history".

### Added

- A saved report can be rebuilt from its `.json` record, so a past run can
  be rendered again (the base for anonymised copies, certificates and
  verification).
- **Record integrity on the cover.** Every Word and PDF report now carries
  the SHA-256 of its `.json` record and a QR code. A phone camera opens the
  run's summary (verdict, test point, cable, key numbers) on
  linkproven.com; the summary lives in the link itself, so nothing is
  uploaded. The text and Excel reports carry the hash and link too. Save
  Options → "Integrity QR + hash on the cover" turns it off (on by
  default).
- **Verify report** (Analysis): pick a run's `.json` record, or right-click a
  listed run, and LinkProven re-hashes it and checks that the Word, Excel
  and PDF reports beside it were made from it.
- **Bench-baseline library.** Keep several named bench baselines (for
  example one per laptop pair) and pick one on Single-Client → Validation;
  rename or delete them there. A campaign can name its baseline (Plan page),
  and choosing the campaign makes it the active one. The panel warns when
  the active baseline was measured on other laptops. The baseline from
  1.1.x joins the library on first launch.
- **Per-cable history** (Analysis → Cables): every Cable ID in your saved
  reports, most recently tested first. Pick one to see each run of it across
  campaigns, laptop pairs and dates, with its verdict, UDP loss trend and the
  baseline that judged it; **Tick these runs** puts them on the charts and
  in Diff.
- **Retest chain.** A retest's report says which attempt it is and lists the
  earlier ones with their verdicts ("3rd attempt · earlier: FAIL …,
  REPEAT …"), and the Plan page's status keeps the earlier verdicts beside
  the newest, so a FAIL never disappears behind a later PASS.
- **Diff, reworked** (Analysis → Diff): pick any two ticked runs as A and B
  (with Swap), switch between the per-case table and a payload × bandwidth
  **matrix** of one metric's change, and read a one-line tally ("B better in
  14 case(s), worse in 3 …"). Cases that ran in only one run say so. Each
  run's test point and cable are shown, and the exported comparison report
  carries the tally too.
- **Photos of the cable** (Single-Client → Record details): add pictures of
  the label and the connectors from disk, each with a caption. They are
  shrunk to about 250 KB and stripped of camera data (GPS, serial numbers),
  saved in a Photos folder beside the report, shown two per row in the Word
  and PDF reports, and their hashes go in the `.json` record so Verify can
  check them. Photos belong to the test point and cable they were added for.
- **One-page cable certificate.** Save Options → "One-page certificate"
  writes an A4 one-pager per test point beside the report: the verdict, the
  cable and test-point facts, the four key numbers, the sign-off lines and
  the QR. In Analysis, right-click a run → "Make one-page certificate" for a
  run saved earlier. Only a run with a verdict gets one.
- **Customer report templates** (Plan page → Templates…): a template holds
  a customer's name and logo (shown on the cover, "Prepared for …"), the
  three sign-off parties, default contract and procedure, which optional
  sections the report keeps, and a filename pattern with `{campaign}`,
  `{train}` and `{cable}`. Choose one per campaign; it fills the campaign's
  empty fields, and each run keeps a copy, so editing the template later
  cannot change a saved report.
- **Anonymised copy** (Analysis → right-click a run, or Save Options): a copy
  of a report to share with a vendor, on a forum or in a bug report. IP and
  MAC addresses, hostnames, adapter names, people, customer and site
  details, and serial numbers become stable tokens (IP-1, Host-1,
  Person-1 …) in every format; the measurements, verdicts and cable IDs
  stay. Photos are left out. The copy goes in an Anonymised folder and never
  shows up as a run or reaches cloud sync.
- **Handover pack** (Plan page): one zip per campaign with every saved run
  (reports, records, charts, photos, certificates), the plan, a status table
  of every test point with its earlier attempts, and a `SHA256SUMS` file
  the client can check with `sha256sum -c`.

### Fixed

- The Record details notes box kept its three-line height (the theme had
  squeezed it to one line).
- A `/` in a cable ID or train set no longer wipes the rest of the report
  folder name ("CML1/2PK211-07" used to leave only "2PK211-07").
- The `.json` record is written before the reports, so a report that fails
  to render (a bad logo, say) no longer loses the run's data with it.
- The anonymised copy no longer turns numbers inside dates or commands into
  tokens, and also replaces computer serials and the server's hostname in
  the raw iperf3 output.
- Saving the same run twice no longer counts it as two attempts in a
  cable's history; session certificates for test points with similar names
  no longer overwrite each other; a library file that can't be read is
  skipped instead of stopping the page.

### Changed

- The `.json` record is written with LF line ends on every machine, so its
  hash is the same wherever it is checked.
- The run summary page the QR opens says its facts are "as printed, not
  checked" until you drop the run's `.json` on it, then checks each one
  against the record and names any that differ.
- Verify says a Word or PDF report *carries this hash* (its cover names the
  record) rather than *matches*: the record is checked, not edits made inside
  the report. Photos are re-hashed and still say *Matches*.
- A certificate or anonymised copy made later from a past run keeps the
  verdict the run was saved with: if today's LinkProven would judge it
  differently, it says so and writes nothing. A certificate saved with the
  run is never replaced (the new one is named `…_reissued_<date>`).
- The customer logo is kept in the run folder, so the report re-renders with
  it on another laptop and the handover pack carries it.
- Diff counts small wobbles as "the same": ±1 % of the offered rate for
  throughput, ±0.1 ms latency, ±0.005 points of loss, ±0.05 ms jitter. The
  tally line says which band it used.

## [1.1.7] - 2026-10-22

### Changed

- **The version sits under "LinkProven" at the top of the side menu**, as
  the same labelled tag the launch splash and linkproven.com show.
- The window's title, and so its taskbar button, is just "LinkProven"; the
  version is on the tag and in About.

## [1.1.6] - 2026-10-22

### Changed

- **The version is a labelled tag on the launch splash**: a pill with a
  tinted brand fill and outline, instead of faint grey text under the
  wordmark. linkproven.com shows the same tag under the wordmark in its
  header, and in its intro and footer.

## [1.1.5] - 2026-10-22

### Changed

- **A report keeps the config its run started with, not just the record.**
  The config, the record and the armed reference are copied when a run
  starts, so applying a Config change before "Save report now" can no
  longer change the config a report ships with or how its cases are judged.
  Multi-Client runs keep theirs the same way.
- **fping options in a profile are limited to ones that can't break the
  results**: `-l -s -D -M -R`, and `-t -r -b -B -H -O` with a number.
  Options such as `-q`, `-A`, `-n` or `-6` passed the old check but emptied
  the latency and loss columns.
- **Sounds play from memory**: no sound cache folder any more. A full sound
  queue drops a per-case cue before it drops an alert or a verdict.
- **Closing LinkProven with the cable already unplugged** still puts the IP
  LinkProven set back to DHCP.
- **In-app updates stage inside LinkProven's own folder**, for portable copies
  too, and always check the download's SHA-256 again there before
  installing; a failed attempt cleans up after itself.
- **Cloud sync (not yet released): a second save of a run uploads.** The
  measurement stays immutable, but a re-save adds its new files and keeps the
  new sidecar as a revision; a save that would change the results is still
  refused.
- The taskbar button follows a run's progress without polling, and the sound
  settings are read once instead of on every sound.

### Fixed

- Stopping on the Client no longer shows the Server a "Client connection
  error" banner; it says the Client closed the connection.
- A preview in the Sounds dialog cuts in even while a sound is being prepared.
- The Server's listener no longer spins if accepting a connection keeps failing.
- Config: Apply refuses while the JSON pane doesn't parse (it used to apply
  the older form values), and a half-typed JSON edit survives a tab switch.
- Wi-Fi and Ethernet crash recovery keep retrying when a restore fails, and
  log when there is nothing to undo.
- Ctrl+S with every export format unticked now says nothing was saved.
- The linkproven.com FAQ sentence about closing the app reads correctly.

## [1.1.4] - 2026-10-22

### Changed

- **A report keeps the record the run started with.** The test point, cable
  ID, ends and the rest of the record are captured when a run starts, and
  the cable fields and the Plan page's "Start this TP" are locked while it
  runs. Editing them mid-run, or loading the next test point before "Save
  report now", can no longer relabel the data; "Save report now" also keeps
  the subset you ran.
- **Closing LinkProven only undoes an IP address LinkProven set.** The
  Ethernet adapter goes back to DHCP on close only when "Set the correct IP"
  put its address there; a static address you typed yourself (a home network
  on 192.168.1.x) stays.
- **The Config tab keeps changes you haven't applied** when you look at
  another tab, and Apply now picks up a JSON-pane edit made a moment before.
- **fping options in a profile are an allow list** (output and probe options
  such as `-t`, `-r`, `-e`); a profile with any other fping option is refused
  with the list. Payloads must be 1–65,507 bytes and bandwidths at least
  1 Mbps (0 meant "unlimited" to iperf3).
- **Loss reads the same in every format.** Excel cells hold the loss worked
  out from the datagram counts and show "<0.001" like the Word, PDF and TXT
  reports; the reference and comparison tables use the main table's
  precision; comparison tables say "Latency" and "Loss", not "Avg" and
  "Packet"; the diff's A/B labels always match its numbers.
- **A multi-test-point session is judged on every test point.** Its sidecar
  verdict covers all segments (a failing TP2 used to read PASS in Analysis),
  and a judged session with a test point that ran nothing reads INCOMPLETE.
- **CSV text cells that start like a formula** (`=`, `+`, `-`, `@`) get a
  leading `'`, so an imported campaign can't run a formula in Excel; a plan
  exported and imported again keeps its labels exactly.
- **Cloud sync (not yet released): runs are immutable in the cloud.** A run
  uploads once; another save of it stays on the laptop. Only an owner
  deletes a run, no report file can be deleted while a run lists it, and a
  campaign id belongs to its workspace.
- **An installed copy stages its updates inside its own folder**, which only
  administrators can write, and checks the download's SHA-256 again there
  before installing; a portable copy checks it again in place.

### Fixed

- **Sounds no longer cut each other off.** Windows plays one sound at a
  time, so "Report saved" and the last case's cue were cut short by the
  sound that followed. Cues now play one after another, and a sound's
  first play no longer freezes the window for a moment.
- **A run ends with one sound.** An aborted sweep used to sound the
  disconnect, then "Run finished", then a warning; now the abort sounds once.
  A continuous run plays its start sound once, not once per test point.
- **Pressing Stop on the Client no longer sounds the disconnect alarm on the
  Server**, and a per-case error the sweep carries on past no longer counts
  as the run's one disconnect (which used to leave a real cable pull silent).
  Stopping on the Server mid-case no longer reads as "client disconnected".
- Stopping while the Client is still connecting no longer raises a "Server
  connection error" banner, and a Stop clicked in the first instant of a run
  is no longer ignored.
- "Quiet during a sweep" no longer silences "Run finished" outside a run.
- A copied path from a toast now pastes into Explorer (hidden wrap
  characters were copied with it). Ctrl+S with every export format unticked
  says nothing was saved instead of "Saved 0 file(s)".
- When iperf3 fails at the start of a case, the case now ends at once
  instead of pinging out its full 30 s.
- iperf3 output with a negative lost count (duplicate datagrams) parses, and
  100 % loss reads "100%" in the Multi-Client live log, not "1e+02%".
- The Server's listener survives a connection reset before accept.
- A reference limit of 0 (e.g. loss ≤ 0) now reads a clean 0 as PASS, not
  MARGINAL.
- Analysis: a new run arriving no longer moves your ticks to other runs. A
  blank export folder exports to the reports folder, not the working folder.
  Notes and run names with `<` or `&` no longer break the comparison PDF.
- The in-app updater refuses to install over a folder that isn't
  LinkProven's own (it would have deleted the other files in it).
- Help and About links open the browser as you, not as administrator.
- Wi-Fi crash recovery keeps retrying if re-enabling Wi-Fi fails. Adapters
  named "WLAN" (localised Windows) are no longer taken for the wired NIC,
  and adapter names with a typographic apostrophe work in PowerShell.
- A malformed cloud-sync outbox note is set aside instead of stopping every
  upload. Plan: a failed campaign save or rename now says so. Config: a
  corrected field clears the red error. The summary sheet closes when the
  run page is rebuilt.

## [1.1.3] - 2026-10-22

### Changed

- **A white logo on the light theme.** In the app (splash, rail, welcome
  tour) and on linkproven.com (header, footer, intro and the tab icon), a
  light page now shows the logo on a white tile with a soft grey edge and
  shadow, and the mark in deeper cyans. Dark pages keep the navy tile, and
  so do the desktop, taskbar and installer icons, which Windows shows the
  same whatever the app's theme.

### Fixed

- The logo and "LinkProven" at the top of the rail now sit on one line; the
  logo used to sit a few pixels lower than the wordmark.
- The site intro's shadows were drawn at full strength, which a dark page
  hid; they now match the icon.

## [1.1.2] - 2026-10-22

### Changed

- **The new icon is the logo everywhere in the app and on the website.**
  The launch splash now builds the navy tile up: the tile fades in, the two
  dots pop in, the pulse draws between them and the glow settles, on the
  same timing as before. The rail, the welcome tour, linkproven.com's
  header, footer, first-visit intro, browser-tab and home-screen icons and
  its link-preview card all use the tile. Word and PDF reports keep the
  flat line mark in their header.

## [1.1.1] - 2026-10-22

### Changed

- **A new app icon you can actually see.** The desktop shortcut, taskbar,
  title bar and installer used the bare thin pulse, which all but vanished
  on a wallpaper. The icon is now the pulse on a navy tile lit from above,
  with a fine bevelled edge and a soft shadow under the mark. The line and
  dots are drawn per size, so at 16 and 24 px the two dots still read as
  dots and the spike as a line. The splash, rail, reports and website keep
  the flat mark.

## [1.1.0] - 2026-10-22

The "Feel" release: you can follow a sweep by ear and from a glance at the
taskbar, notices no longer block the window, and the keyboard reaches every
page.

### Added

- **A sound for each moment.** Run start, warm-up settled or failed, each
  case (clean or with loss), a retry, run finished, the four verdicts (PASS,
  FAIL, REPEAT, INCOMPLETE), report saved, an error, a Wi-Fi block, a
  disconnect and a question each have their own sound. Choose **Sonar**
  (soft pings with an echo, the default), **Tick**, **Retro** or **Silent**
  per event, with a ▶ preview, under Setup → Appearance → **Sounds…**. The
  sounds are generated by the app itself (no audio files ship) and played
  through Windows.
- **When to stay quiet.** Volume; **Quiet during a sweep** (only the run
  start, the verdict, errors, Wi-Fi blocks and disconnects); **Respect
  Windows "Do not disturb"** (silent in presentation mode, a full-screen app
  or quiet hours, with errors and disconnects still allowed through); and
  **Use Windows system sounds instead** for anyone who prefers their own
  sound scheme. Button-click and page-change ticks are there too, off by
  default.
- **Never just a sound.** When LinkProven is behind other windows its
  taskbar button flashes for a verdict, an error or a disconnect. While a
  test runs, the button fills like a progress bar, and turns red after an
  error. On the Results tab each case's cell flashes once as it finishes,
  unless Windows animations are off.
- **Notices at the bottom right.** "Report saved" (with **Open folder**),
  "Nothing to fix", "Sweep stopped, nothing saved" and the other notices
  that needed no answer used to open a window you had to close. Now they
  appear at the bottom right and close after about 5 s; hover one to keep
  it open. They are read out by screen readers and never cover the run
  summary. Questions still wait for you.
- **Keyboard shortcuts.** Ctrl+1 … Ctrl+9 and Ctrl+0 go to the ten pages,
  F5 runs, Esc stops (after asking), Ctrl+S saves the report, F1 opens Help
  for the page you are on, and Ctrl+/ lists them all. The rail and the
  Run / Stop buttons show their keys.

### Changed

- The old single "Play notification sounds" switch is now the master
  switch beside **Sounds…**. A disconnect or warm-up failure sounds when it
  happens, not again when the run ends.

### Also in this release

- **Cloud sync, opt-in (platform P2; not active in any build yet).** Sign in
  without a password: Google or Apple in your own browser, or a 6-digit
  code from your email. Then turn on **Upload saved reports to my account**
  on Save Options. Saving never waits for the network: each run is queued
  in `%APPDATA%\LinkProven\outbox` and uploaded in the background, with
  retries. A sign-in token and the account's email are kept in Windows
  Credential Manager; the browser sign-in runs as you, never as
  administrator.
  The panel appears only in a build that has a cloud environment, and none
  does until the hosted projects exist; until then the app behaves as if
  sync did not exist.
- Supabase backend for it: workspaces (a personal one per user; teams
  later) owning `devices`, `campaigns` (with their plans), `runs`,
  `run_sidecars`, `run_points` and `run_files`, the private `reports`
  bucket and `ingest_run()`, with every client write going through that one
  function. Deleting a user's account keeps the workspace's records. See
  `docs/adr/0001-platform-backend.md`.

- **Stable ids (sidecar schema 9).** Every run gets a `run_uuid` when it
  starts, so all saves of one run are the same run, and its sidecar records
  `utc_offset_min` so the start time is a real instant wherever it is read.
  Every campaign file gets a permanent `id`, kept through renames and
  written into each record saved under it; older campaign files get one the
  first time they are opened. Older reports read exactly as before.

### Changed

- Campaign status reads saved runs through `core.run_index`, the code the
  cloud's index is tested against, so each saved run gives the same test
  points and verdicts on the Plan page as in the portal.
- A test-point number typed in Arabic-Indic digits (`TP ٣`) is still read as
  `TP3`; other scripts' digits are no longer treated as numbers.

## [1.0.0] - 2026-10-21

PingPair is now **LinkProven** (linkproven.com). This is the first LinkProven
release and a fresh start: it carries everything from 0.8.0 to 0.9.0, and it
does not take over a PingPair install's settings.

### Changed

- **New name everywhere.** The window, rail, splash, About, Help, welcome
  tour and every report format now say LinkProven, with the two-tone
  **Link**Proven wordmark beside the same pulse mark. Reports link to
  www.linkproven.com.
- **New identifiers.** The program is `linkproven` (`python -m linkproven`).
  Settings live under `LinkProven`, data under `%APPDATA%\LinkProven`, and
  firewall rules are named `LinkProven … (in)`. Reports are saved as
  `LinkProven_<time>`. Environment switches are `LINKPROVEN_*`.
- **Updates come from github.com/mhmd2520/Linkproven.** PingPair 0.6.3
  installs keep checking the PingPair repository and stay on 0.6.3; install
  LinkProven alongside them.
- The window title, About and the installer show the version as
  **v1.0.0** ("LinkProven v1.0.0"), like the splash and welcome tour.
- **Releases carry the installer and its checksum beside the .zip.** The
  updater now checks the .zip against its own `.sha256` by name. It used to
  take whichever checksum the release listed last, which could have been the
  installer's and would then have refused the update.

## [0.9.0] - 2026-10-18

The Campaign release: PingPair now keeps track of a whole train's test
points, not one sweep at a time.

### Added

- **A Plan page for the test campaign.** It holds the train set, location,
  contract, procedure and work order, the default cable, who tests and who
  witnesses, and the test points with both ends, design length and breaks.
  Test points can be typed, laid out as TP1–TP8 in one click, or imported
  from a CSV copy of the procedure's results table. Each row's status (PASS,
  FAIL, REPEAT, INCOMPLETE, not run) is read from the saved reports, and the
  page names the next test point to run. Every change saves as you make it.
  With **No campaign** selected, PingPair and its reports work as before.
- **A richer "Cable under test" record on Single-Client.**
  - The test point is a picker filled from the plan. Picking one fills its
    Cable ID and ends, and "tp 3" is saved as "TP3".
  - Cable ID suggests IDs from the plan and from earlier reports, and a
    barcode scanner works in it.
  - Length takes metres or feet and is checked against the design length
    and the 100 m channel limit.
  - **Record details…** holds the ends, the cable type, the conditions
    (temperature, humidity, train state), a witness tick and a note.
- **Required fields.** A campaign can require Test point, Cable ID, Tested
  by and more. A validated run with one missing asks first: **Fill now**, or
  **Run anyway**, in which case the report says it is not a valid record.
- **A context bar on every page** shows the campaign, train, test point,
  cable and length, so a report is never saved under the previous test
  point's cable.
- **A summary sheet replaces the finished popup.** It slides in from the
  right with the verdict, its four numbers and the files written, and says
  what to do on FAIL or REPEAT. It offers **Next: TP5** and **Retest TP4**.
  A retest's report names the run it repeats.
- **Test kit on the record.** Each laptop's model and serial number, its
  network card and driver version, and whether the card is a USB adapter
  are recorded with the evidence. When the laptop pair differs from the
  bench baseline's, the verdict's comment says so.
- **Link drops and speed changes are evidence.** The link is watched for
  the whole sweep, including the gaps between cases. Any drop or
  renegotiation fails criterion (1) with its time. It is listed in the
  report and marked on the sweep timeline.
- **Battery guard.** Before a run on battery, PingPair compares the time
  left with the sweep's estimate and asks before starting. A Server laptop
  low on battery is named in the log and the summary sheet.

### Changed

- Reports with a campaign carry its record: the rows on the cover, a
  sign-off pre-filled with names, organisations and roles, the train in the
  running header, and train set / ends / design length columns in the CSV.
  The sidecar is now schema 8, with the record in a `record` block and each
  test point's Cable ID in a session's segments.
- **A new PingPair logo.** The badge is gone. The two dots and the pulse
  sit on a transparent background on both themes. The pulse is a single
  thin, sharp, symmetrical spike, with a soft cyan glow. The app icon, the
  side menu, the welcome card, the report header and the website all use
  it. Small icons (the taskbar, the title bar, browser tabs) use a heavier
  version so the spike stays visible.
- **The launch splash animates.** The dots appear, the pulse draws from
  one to the other, then the name, the glow and the version follow. It is
  the same 2.2-second animation the website plays on a first visit. The
  main window is built once the animation has finished, so it no longer
  stutters. With Windows animations turned off, the splash shows its
  finished frame.

### Fixed

- The "Pair" half of the name in the side menu now follows the theme. It
  was always the bright cyan, which is hard to read on the light theme.

## [0.8.2] - 2026-10-17

### Fixed

- **The selected page in the side menu is readable again on the dark
  theme.** Its label and icon were white on bright cyan (1.8:1 contrast) and
  all but disappeared. They are now dark on the cyan (10.4:1). On the light
  theme the highlight is one step darker, so its white label reads 5.4:1
  instead of 3.7:1.
- The menu icons take the theme's colours as soon as the window opens,
  not only after the theme changes.

## [0.8.1] - 2026-10-15

What the first two bench runs on 0.8.0 (V11, two cables, both PASS) showed.

### Fixed

- **The live throughput chart now draws while the case runs.** Cygwin iperf3
  buffered its per-second rows when its output went to PingPair, so they all
  arrived as the case ended. The chart filled for a moment, then the next
  case cleared it. The client now runs with `--forceflush`.
- **The sweep timeline's "now" line follows the running block.** It was
  placed by total elapsed time against estimates and fell a block or more
  behind on a long sweep. The running case (and the warm-up) now fills from
  its own start, the line rides that edge, and "100%" appears only when the
  sweep has finished.
- **No console window during start-up.** Every program PingPair starts is
  now created without a console window, including any started by a library.
  If one ever appears again, the log names the program and the code that
  started it.

### Changed

- **Splash:** the PingPair mark in 3D (lit, extruded, with glossy nodes), with
  no slate box behind it and the name below.
- **Run page layout:** Subset and Continuous now share the left column and
  Cable under test the right, so the two columns come out about the same
  height and the stretched empty band is gone. Margins are unified.
- **Field hints are written directly** ("TP3", "Car A ↔ Car B", "12.50"),
  with no "e.g." and no other company's name in them.
- **A note on the Run page** asks for Test point and Cable ID before a
  validated run, since both go into the report's Table-2 row and sign-off.
- **Reports:**
  - The case-matrix figure marks a case over the link's capacity with ▲, as
    the app does.
  - "How to read" explains why ping times run to a few hundred ms in the
    cases that fill the link: the pings wait behind the test traffic.
  - PDF tables have a little more padding, with more space under the Table-2
    row.

## [0.8.0] - 2026-10-14

The redesign. The window now fits a laptop, every run is drawn as well as
tabled, reports open on their verdict, and PingPair can be installed like
any other Windows app.

### Changed — the window (Concept A · Rail)

- **A left navigation rail replaces the top tab bar.** It shows icons and
  names on a wide window and icons only on a narrow one. A dot marks the page
  a warning is about.
- **Every page scrolls, and none scrolls sideways.** The window used to need
  1200×720, which is more than a 1366×768 laptop has at 125 % scaling (about
  1093×614 usable), so fields collapsed. It now fits down to 860×500, which
  covers 150 % scaling too. Side-by-side groups stack and form columns re-flow
  (4 → 2 → 1) when they don't fit.
- **The run dock.** On Single-Client and Multi-Client, Run / Stop, the status
  line and progress are pinned under the page and never scroll away.
- **Status chips.** Role, link and target sit in one row at the top. A
  warning collapses to an orange chip; a click opens it again.

### Added — run visuals

All visuals are drawn from data PingPair already records, on dark panels in
both themes.

- **Single-Client:**
  - A **Results** tab with:
    - the case matrix (Verdict / Loss / % offered / Avg ms on fixed
      best-to-worst scales; a click takes a case in or out of the next
      run);
    - throughput as % of offered;
    - latency range per case;
    - wire load per case (payload + 66 B against the link);
    - reference bands with the worst case marked.
  - The **Validation** tab gains:
    - the link diagram (both NICs, the cable, the 100 m channel limit);
    - "Did the cable deliver?" (Client card sent against Server card
      received);
    - payload labels on the loss-per-second chart.
  - The progress bar becomes a **sweep timeline**: warm-up and every case to
    scale, retries marked, and a "now" line.
- **Setup:** the laptop readiness checks as a ring. A click on a failing
  segment opens the fixes.
- **Analysis:** a **Matrix** tab for the first ticked run, and **vs Baseline**,
  which shows each case's loss against the bench baseline.
- **Multi-Client:** one bar per simulated client against the offered rate,
  with slow clients in amber.

### Changed — reports

- **The verdict is on page one.** A PASS / FAIL / REPEAT / INCOMPLETE tile,
  four key numbers and the Table-2 row sit on the cover, with one tile per
  test point for a session. Before, a forced page break pushed the verdict to
  page 2. A report with nothing judged gains no verdict.
- **Page numbers** ("Page X of Y"), a running header (run ID, test point) and
  a footer in Word and PDF.
- **A sign-off block** (Tested by / Witnessed by, with name, organisation,
  signature and date) in Word, PDF and text.
- **One look across all five formats:** one palette (navy, brand cyan, four
  verdict colours), Inter in the PDF, the record in portrait and only wide
  appendix tables in landscape. Metrics rows are coloured by case result, and
  a short "How to read this report" box replaces the dense captions.
- **The case matrix and the lost-per-second strip appear as figures** in the
  report body.
- **Excel opens on a branded Summary sheet** with the verdict; the raw grid
  is now the "Results" sheet.
- **CSV** gains `test_point`, `cable_id`, `case_result` and `cable_delivered`
  for a validated run. A run without validation keeps the old header.

### Fixed

- A multi-segment report judged every test point's reference on the first
  segment's cases. Each test point is now judged on its own.

### Added — installing

- **An installer** (`PingPair-0.8.0-setup.exe`) puts PingPair in Program
  Files with Start-menu and desktop icons. Installed copies save reports and
  profiles in `Documents\PingPair`. Uninstalling never deletes reports. The
  portable folder still works as before.
- **The `_internal` folder is hidden**, so the portable folder shows only
  `PingPair.exe` and `Reports`.
- The in-app updater keeps an installed copy installed, and refuses a broken
  bundle that has no `_internal` folder.

## [0.7.5] - 2026-10-14

A full code review of Phase V (five parallel reviewers) found places where a
verdict rested on evidence it did not have, where the screen disagreed with
its own report, and where a report described a different run from the one
measured. All are fixed, each with a regression test.

### Fixed — the External-IP dialog

- The "External IP change detected" dialog no longer opens over the launch
  splash. The check waits until the main window is on screen.

### Fixed — verdicts

- **Pressing Stop no longer shows FAIL on screen** while the saved report
  says INCOMPLETE. The live Validation panel and the between-segments
  dialog now judge exactly what the report judges, including earlier
  attempts at a retried case.
- **A missing network-card count is "not recorded", never 0.** A Server that
  sent no packet count used to make the report blame the cable for every
  frame the Client sent.
- **The Client counts card traffic over the same span as the Server.** It
  starts at SERVER_READY and stops as CASE_DONE goes out, just inside the
  Server's window, never after it. The Client used to start later and stop
  earlier, so a few control frames counted only on the Server's side could
  hide frames the cable dropped.
- **Laptops that did not settle no longer excuse a short card count.** A
  case the cable did not deliver is FAIL, not REPEAT.
- **The link speed is the slower laptop's.** With a 1000/100 Mb/s pair, or
  with no link speed read at all, a case the link cannot carry is no longer
  failed on throughput.
- **The live grid colours each case from the same judgement as the
  verdict**: the loss limit, the bench baseline and earlier attempts. It
  used to paint any loss red, even one within the bench baseline.
- A grid cell with no datagram count reads "n/a", not a green "0". Every
  loss on screen and in reports goes through the `<0.001` formatter. A
  NaN reading is "not recorded" on screen, as in the report.
- A bench baseline can no longer come from a one-PC continuous session, from
  a run made with validation off, or from a report older than 0.7. This
  applies to both "Use last run" and "Load from report…". A baseline would
  quietly loosen every case's loss limit.
- An unrecorded NIC error count no longer crashes the save of a lossy run,
  and no longer reads as "0 errors" in the warm-up.

### Fixed — reports

- **"Validation off" now means the old reports**, as the setting promises:
  no laptop snapshots, NIC counters, warm-up or retries are recorded. The
  Server's first reply is again a 10 s wait, not 30 s.
- The report records the Server address the cases actually ran against when
  the Client's "Server host" override is set. It used to record the
  profile's address, commands included.
- Why a laptop's state could not be read (a PowerShell timeout, no wired
  adapter) is now logged and shown as a Notes row in the evidence table.
- Saving every format judges the run once, and parses each case's Server
  JSON once.

### Fixed — robustness

- A warm-up that measures nothing (the Server could not bind, the firewall
  blocks iperf3, the link went down) stops at once and lets the real error
  show. It used to try three times and then advise checking mains power.
- If the link drops during the warm-up, the sweep stops with the "cable
  unplugged" message instead of running one more doomed case.
- A retry that is stopped, or that fails to measure anything, no longer
  replaces the measured attempt. A failed retry is listed, and no further
  retries run.
- Stop, close and role switches no longer wait out a 12–20 s PowerShell
  probe, which could outlast the window's shutdown wait. The probe is
  killed instead, including the Setup tab's laptop check.
- The laptop check no longer runs while "Apply all fixes" is restarting the
  network adapter, and no sweep or Multi-Client run starts during it.
- A failing laptop check no longer leaves the box stuck on "Reading…".
- An older Server is given no warm-up (before 0.7.0) and no retries (before
  0.7.4). It would count them as sweep cases ("case 23 of 20"). A warm-up
  whose receiver counted 0 datagrams is "could not run", not "settled".

## [0.7.4] - 2026-10-14

The bench is clean on 0.7.3: both UGREEN cables PASS (0 of 15.2 million
datagrams and 0 of 71,668 pings lost). One earlier run read REPEAT on the
case that fills the link hardest (200 B / 90 Mb/s, ~47,000 datagrams/s): a
~0.2 s pause on the Server laptop overflowed the 1 MB buffer, while the
cable delivered every frame. This release sets the defaults that make a
loss-free run the normal case, at the user's request.

### Changed

- **Cable validation is on by default.** Every two-laptop Single-Client
  sweep gets the warm-up, retries and the Table-2 verdict without a trip to
  Config. A Loopback (single-PC) run is never judged — there is no cable —
  and its report carries no verdict.
- **UDP buffer default 2 MB** (`-w 2048K`): about 0.2 s of cushion at the
  heaviest case, covering the pause seen on the bench. With fping's 1 s
  timeout (0.7.3) the larger send queue costs only ping latency in the cases
  that fill the link (up to ~0.2 s), not lost pings.
- **iperf3 and fping run at Windows high priority** (Config → Test plan, on
  by default), so background work (Defender, Windows Update, indexing)
  pauses them less often. Each laptop applies its own setting.
- **A lossy case is retried up to twice** (was once), stopping at the first
  clean attempt; every attempt stays in the report. Config → Cable
  validation → "Re-run a lossy case, up to N".
- **Each test point carries its own Cable ID.** The between-segments dialog
  asks for the next test point's cable (prefilled with the last one); the
  session Table-2 and each per-test-point report use it.

### Fixed — whole-app review (5 parallel reviewers)

Verdict and reports:
- A clean retry no longer washes out a cable fault: a lossy case whose card
  counts came up short is not retried, and an earlier attempt that lost
  frames on the cable fails the case even if the retry was clean.
- A run stopped part-way reads INCOMPLETE, never PASS on the cases it
  managed; a case the operator stopped is not counted as a cable failure.
- A case with no throughput reading, or with nothing received at all, is
  "not recorded" — it used to pass.
- A lost ping is put down to the laptop only when its reply provably reached
  the Client's card; the warm-up REPEAT rule now needs a loss failure with
  clean NIC counters (not a dropped case or unrecorded counters).
- A loss below 0.001 % prints "<0.001", never "0.000" beside a FAIL.
- The session banner no longer says "ALL TEST POINTS PASS" above a test
  point that never ran.
- A TCP sweep is never judged (no datagram counts; the warm-up could never
  settle and blocked the sweep); a Loopback run gets no on-screen verdict
  either, matching its report.
- iperf3's exponent loss text (`7.2e-05%`) no longer turns a 1-datagram loss
  into an errored case.
- Excel no longer turns a Cable ID "0042" into 42; amber, not red, for a
  lossy row whose card counts were not recorded.
- A Loopback or incomplete run can no longer become the bench baseline.

App:
- An aborted test point in a session no longer throws away the test points
  already finished — you are offered to save them.
- A warm-up stop explains the readiness checks instead of listing
  connection causes; the Server no longer shows "case 21/20" after a retry.
- "Apply all fixes" is refused during a sweep (it restarts the adapter);
  closing the app during a slow fix no longer crashes; the readiness box
  follows a role change on the Setup tab.
- The Client's "Server host" now reaches iperf3 and fping, not only the
  control channel.
- Stop pressed just before a case spawned no longer runs ~30 s of fping.
- The primary adapter is the one holding a test-subnet address (then a
  linked, address-less wired card) — a docked laptop no longer had its
  office card set to 192.168.1.x, measured or reverted.
- The Ping tab and the gateway check count only real replies (`TTL=`), so
  "Destination host unreachable" is no longer a received ping; ping output
  is decoded in the console code page; `ping` and `control` are pinned to
  System32.
- Self-update on a profile path with non-ASCII characters is refused with a
  clear message instead of leaving the About tab stuck on "Updating…".
- Multi-Client: binds to the client IP only when this PC holds it; report
  times are the run's own, not the moment Save was clicked; closing during
  the preflight no longer crashes; a Stop just before iperf3 starts is
  honoured; TCP capacity uses full-size segments; iptables port ranges use
  `5201:5230`.

Security:
- Peer- or user-supplied text can no longer inject markup into the PDF (a
  hostile Server could make the PDF fetch a remote image) or a live formula
  into Excel; protocol errors no longer echo the peer's value.
- A malformed reply from the other laptop costs one field, not the sweep.
- A profile can no longer pass fping `-f/--file`, `-g/--generate` or a
  network path.
- Status labels that show peer text are plain text.

## [0.7.3] - 2026-10-13

The first runs on 0.7.2 lost no UDP datagrams in any of 40 cases and read
REPEAT on ping loss alone (5.3 % and 5.2 %) — and the 1 MB buffer had
barely changed the ping figures. Every case's *maximum* ping sat just under
10 ms. fping's own help explains it: the reply timeout is 500 ms "except
with -l/-c/-C, where it's the -p period". PingPair runs fping with
`-c` and `-p 10`, so **every reply slower than 10 ms has been reported as a
lost ping**, in every version. At 90 Mb/s a full link queue makes most
replies slower than that; the Client's card received them all.

### Fixed

- **fping now waits 1 s for each reply** (`-t 1000`, Config → Test plan →
  **fping Timeout (-t, ms)**; 0 = fping's own default). Applies to the
  Single-Client sweep and the Multi-Client tab; a `-t` in fping's Extra args
  wins. Pacing is unchanged (300 probes at `-p 10`: 4.83 s without, 4.82 s
  with). Expect ping loss near 0 and higher, true, maximum ping times in the
  70-90 Mb/s cases.

## [0.7.2] - 2026-10-13

The first runs on 0.7.1 lost no UDP datagrams in any of 40 cases — and
almost every ping in the 90 Mb/s cases (5 of 1,886 answered at 200 B /
90 Mb/s, 42-53 at 600 B / 90 Mb/s, 9-30 lost in other 70-90 Mb/s cases).
The replies did come back: the Server's card sent them and the Client's
card received them, after fping (500 ms timeout) had given up. iperf3's
`-w` is client-only and sizes both directions, so 0.7.1's 4 MB was also
the Client's send queue; a case at or over the link's capacity fills it,
and each ping waited ~0.4 s behind it.

### Changed

- **UDP buffer default 1 MB** (`-w 1024K`): about 0.1 s of traffic either
  way — 16x the old 64 KB receive cushion, well inside fping's wait. Cases
  at or over link capacity will show ping latency up to ~0.1 s (the queue,
  measured honestly); those are not judged on ping. The setting was renamed
  (`udp_buffer_kb`) so a profile saved by 0.7.1 drops its 4096.

### Added

- **UDP socket buffer** table in the report's evidence section: the size
  each case asked for and the receive buffer the Server's iperf3 actually
  got, read back from the Server.

## [0.7.1] - 2026-10-13

The first two cable runs on 0.7.0 lost packets on two UGREEN cables that
had read 0 % before, and 0.7.0's own evidence showed where they went: in
every lossy case the Server's network card had received every packet the
Client's card sent, with no NIC errors. iperf3 never got them because
Windows gave it a 64 KB UDP receive buffer — about 10 ms of 200 B traffic
at 50-90 Mb/s — and every run so far, back to v0.2.4, had that buffer.

### Changed

- **The sweep asks iperf3 for a 4 MB UDP buffer** (`-w 4096K` on the
  Client; iperf3 passes it to the Server, so the receiving laptop's buffer
  grows too — verified on the bundled 3.21: 65,536 → 4,194,304 bytes).
  Config → Test plan → **UDP buffer (iperf3 -w, KB)**; 0 restores iperf3's
  default. UDP only — on TCP `-w` is the window and would change what a case
  measures.
- **REPEAT when the cable is proven to have delivered every packet.** Each
  case's acceptance row now compares the two cards' counters: the Server's
  card must have counted every frame the Client's card sent (no allowance),
  and the Client's card every reply (within 20 background frames per case,
  the multicast chatter a card filters out). When every failing case balances and no card counted a damaged
  frame, the verdict is REPEAT, not FAIL, and the Comment says how many
  datagrams reached the Server's card and were dropped inside the laptop.
  A short count or any NIC error stays a FAIL.
- **The warm-up is judged on loss and NIC errors.** 0.7.0's 2.0 ms average
  ping limit would have stopped sound sweeps — good cables on settled
  laptops averaged 1.5-2.5 ms at 200 B / 50 Mb/s. The ping limit is now
  optional (**Also ping ≤**, off by default). The setting was renamed
  (`warmup_ping_limit_ms`) so a profile saved by 0.7.0 drops the old value.

### Added

- **Cable delivered** column in the report's case-by-case table, and
  **Server card received** in the evidence section's lossy-cases table.
- Amber "lost inside a laptop" cells on the Validation sub-tab's grid.

### Fixed

- The evidence section said a loss spread over a case points at the cable.
  It does not — the bench lost datagrams spread over 26 of 31 s that the
  Server's card had received. The column is now **When**, and the caption
  points at the card counts.

## [0.7.0] - 2026-10-12

Cable validation. Bench runs on a train project's on-board LAN showed that
a run's packet loss often said more about the two laptops than about the
cable: the same 2 m patch cord lost 6.24 % on one run and nothing on the
next, and every lossy run had laptops that had not settled (on battery,
power-saving NIC features, a small receive buffer, Windows still busy after
start-up). This release makes PingPair notice that state, record the
evidence that tells a cable fault from a laptop drop, and give the cable a
PASS / FAIL verdict in the shape of the test procedure's Table-2.

### Added

- **Cable validation (Config → Cable validation).** Off by default. When on,
  every Single-Client report leads with a verdict — PASS, FAIL, INCOMPLETE
  (a criterion had no evidence) or REPEAT (losses on laptops that never
  settled) — judged on four criteria: both NICs at the expected speed in
  full duplex; ping loss 0 %; every case at ≥ 99 % of the throughput it can
  deliver with 0 % UDP loss (or no worse than the bench baseline); and no
  NIC receive/transmit errors on either laptop. The scope is all cases by
  default, or only those up to a chosen bandwidth. A case that asks for more
  than the link can carry (200 B at 90 Mb/s needs ~120 % of 100 Mb/s once
  each packet's 66 B of overhead is counted) is judged on loss only.
- **The Table-2 row, ready to copy:** Test point, Cable, Loss % (lost ÷ sent
  over the scope, packet-weighted, from the receiving laptop's own counts),
  Pass / Fail and a one-line Comment, in Word, PDF, text and Excel.
- **Laptop readiness on the Setup tab.** Each laptop checks itself: mains
  power, Windows power mode, the adapter's Receive Buffers, its energy-saving
  features (Energy Efficient Ethernet, Ultra Low Power Mode, Green Ethernet …),
  Speed & Duplex and the link. "Apply all fixes…" switches to Best performance
  and applies the adapter changes with a single adapter restart — only after
  you confirm the exact list.
- **Evidence in every report** ("Link and laptop evidence"): both laptops'
  link, duplex, power and NIC settings at the start of the run; each NIC's
  error and discard counters over the run; the receiving end's exact
  lost / sent counts per case and in which seconds the loss happened — a
  one- or two-second burst points at a laptop, loss spread across the case
  with NIC errors at the cable.
- **Warm-up.** With validation on, short unrecorded settle runs precede the
  sweep until the laptops lose nothing and ping fast; if they never settle
  the sweep is stopped (or, if you choose, run and marked).
- **One retry for a lossy case** that showed no NIC errors, with both attempts
  kept in the report.
- **Bench baseline.** Any sweep can be made the baseline (Validation tab →
  Use last run, or Load from report…); it is stored inside every report it
  judges, so a later change cannot re-judge an old report.
- **Validation sub-tab on Single-Client:** a payload × bandwidth grid coloured
  as each case finishes, packets lost per second across the sweep, live NIC
  error tiles for both laptops, the warm-up state and the running verdict.
- **Test-point sessions.** Continuous mode numbers the next segment for you
  (TP3 → TP4), shows each test point's verdict between segments, writes a
  Table-2 with one row per test point, and can also save each test point as
  its own report. The new `{tp}` filename token (e.g. `Test2-{tp}`) names
  them. Test point and Cable ID sit beside Cable length on the Single-Client
  tab.

### Changed

- The sweep sidecar is now schema 7: per-case UDP / ping counts, NIC counter
  deltas and retry history, plus `evidence` and (with validation on)
  `acceptance` blocks. All additive — older readers ignore them.
- A v0.7 Client asks the Server to describe its laptop and to send its NIC
  counters; the additions are optional message fields, so mixing versions
  still works (the missing evidence reads "not recorded").

### Fixed

- **Stopping a continuous run no longer strands its finished segments.** The
  stop message pointed at "Save report now", which could only ever save the
  last single sweep; it now offers to save the completed segments as the
  session report.
- The save dialog said `{time}` gives HHMMSS; it gives HHMM.

## [0.6.3] - 2026-08-25

The product description had outgrown the app. It still promised a fixed
20-case test between two laptops, which stopped being the whole story once
the grid became editable, the Multi-Client tab arrived, and Loopback made a
second machine optional.

### Changed

- **The tagline is now what the app actually does** — "PingPair automates
  latency and throughput testing on your network — configurable sweeps,
  multi-client load tests, or a single-PC run — and turns every test into a
  ready-to-file Word, PDF or Excel report." It is rolled out everywhere the
  old one lived: the website hero, page titles, social preview cards, search
  metadata and both FAQ answers; the About tab; the first-boot welcome brief;
  and the README openers.
- **The Quick Start tour and the site's capability cards match it.** The tour
  now opens on "a configurable grid of test cases — 20 cases by default"
  rather than "a fixed 20-case LAN test", and the whole tour says "machine"
  where it used to say "laptop" — the two ends have been able to be VMs or
  embedded computers for a long time. The site's first capability card is now
  "Configurable sweep, hands-off".
- **The user guide frames the 4 x 5 grid as the default it is**, not as the
  only grid, and points at the Config tab for changing it.

### Fixed

- **Two timing figures left over from 0.6.0.** That release paced fping's
  probe count so a case stops ~17 s past its own end, cutting a full sweep
  from ~16 minutes to ~11 — but the online docs still said "16 minutes for
  the full 20 cases" and the user guide still described a case as taking
  "~50 s". Both now read the real numbers (~11 minutes, ~31 s per case),
  checked against `estimate_case_wall_s` rather than against the old prose.

## [0.6.2] - 2026-08-19

Two findings from reading the app log after a v0.6.1 run.

### Fixed

- **A Multi-Client run is no longer reported as a corrupt file.** Multi-Client
  runs are saved into the same reports tree as sweeps and are deliberately
  excluded from the Analysis tab, which compares 20-case sweeps. That
  exclusion was signalled with the same error as an unreadable file, so the
  folder scan counted a perfectly good report as a parse failure: the log said
  `skipped malformed sidecar`, and the status bar pinned `0 run(s) loaded ·
  1 couldn't be parsed (see log)` — the wording, and the never-auto-clearing
  treatment, reserved for genuine corruption. "Not a sweep" is now its own
  signal: the scan passes over such a run without counting it, notes it once
  at INFO, and does not re-examine it on every later scan. A sidecar that
  really is unreadable is still counted and still warns.

### Added

- **Saving a report set is recorded in the log** — one line naming the folder
  and the formats written. A run's whole output previously left no trace, so
  the log could not corroborate that a run had happened or where its files
  went; that matters most for an automatic save the operator never pressed a
  button for.

## [0.6.1] - 2026-08-19

Two findings from reading a v0.6.0 multi-client run — its live log and the
five report files it saved.

### Fixed

- **A clean run no longer closes its live log claiming a lost ping.** The
  Multi-Client log summarises fping into one line a second, and counted any
  line containing "unreachable" as a lost probe. fping's end-of-run summary
  block contains the row `       0 unreachable` — so **every** run added one
  loss that never happened, and swallowed that row on the way, leaving a
  summary that read `1 alive` then `0 unknown addresses` with a hole between
  them. A run measured at 1,886 sent / 1,886 received ended its log with
  `(1 lost)` while the report saved beside it read 0.00 % loss. Only lines
  carrying a probe's own `<target> : [<seq>],` stem are counted now, so a
  timed-out probe still counts exactly once and fping's ICMP-unreachable
  warnings — which describe a probe that times out and is counted on its own
  line — are shown verbatim instead of being counted a second time.
- **The same section is named the same way in every Multi-Client report
  format.** One saved run's `.docx` headed a table "Per Simulated Client"
  while its `.txt` headed the same table "Per simulated client", and the
  workbook's load-calculation sheet disagreed with its own title cell. The
  headings were per-writer literals; they are shared constants now, in the
  document title case the sweep's reports already use.

## [0.6.0] - 2026-08-19

A review pass over speed, data integrity and silent failures. The headline
change corrects measured numbers in every sweep report, so results produced
by 0.5.1 and earlier are not directly comparable with results produced by
this version — see the first entry.

### Fixed

- **Each case's latency and loss are now measured over the same window as
  its throughput.** fping is asked for a fixed number of probes, and that
  number was worked out as though `-p 10` meant one probe every 10 ms. It
  does not: the bundled fping cannot send faster than about one probe every
  **15.9 ms** — measured at `-p 10`, `-p 12` and `-p 15`, which all deliver
  300 probes in 4.78 s. So a 30 s case asked for 3000 probes, fping needed
  47.7 s to send them, and iperf3 had stopped after 30. The last ~1113
  probes — **37 % of every case's ping sample** — were collected on an idle
  link and then averaged into the case's reported minimum, average and
  maximum latency and into its loss ratio, pulling the latency down and
  diluting the loss. The count is now derived from the period fping can
  actually keep, so it stops when the load stops.

  This was documented, in the Help tab and the README, as an unavoidable
  consequence of Windows' ~15.6 ms timer granularity. It is not: raising the
  system timer resolution to 1 ms with `timeBeginPeriod` leaves fping's
  pacing unchanged (3.185 s → 3.123 s over 200 probes, inside noise). The
  floor is inside fping's own Cygwin loop. Framing it as an OS limit is why
  nobody asked whether it had to cost what it cost.

- **A 20-case sweep now takes about 11 minutes instead of about 16.** Same
  cause: the case runner blocks on fping, so fping's overshoot set the pace.
  A 30 s case costs ~31 s rather than ~48. No measurement was shortened —
  the ~5½ minutes removed from a sweep were spent pinging an idle link.

- **Watching a sweep no longer competes with measuring it.** The Single-
  Client tab redrew the latency chart and appended to the live log once per
  incoming fping reply, ~63 times a second — measured at 3.05 ms per line
  offscreen, so a 30 s case spent **5.76 s of GUI thread**, ~19 % of a core
  continuously, on the machine generating and timing the traffic. Lines are
  now buffered and the curves repainted on a 100 ms timer, the same
  treatment Round-32 gave the Multi-Client log: 962 ms for the same case.
  The chart's point buffers are also flat lists rather than tuples, which
  removes a per-line rebuild that grew with the case. The Ping tab's log got
  the same buffering.

- **A control-channel read timeout now bounds the whole call.** It was
  applied once and then re-armed by every `recv`, so a peer sending a byte
  at a time could hold a `read_message(timeout_s=15)` open indefinitely
  while the sweep waited and the UI showed nothing wrong. The socket's
  previous timeout is also restored on the way out, so a later blocking read
  cannot inherit this one's.

- **Chart PNGs that fail to write now say so.** The failure was swallowed
  whole: the operator ticked the box, got a report folder with no `Charts/`
  in it, and had nothing anywhere to explain why. Still best-effort — the
  rest of the report saves — but logged. A missing matplotlib now warns once
  at import for the same reason.

- **A truncated subprocess capture is flagged rather than returned as
  complete.** If a reader thread is still delivering output when the process
  ends, what was captured is a prefix — and downstream a truncated iperf3
  document is indistinguishable from a tool that produced nothing.

- **`nan` and `inf` can no longer reach a numeric workbook cell**, where
  Excel renders them as `#NUM!` and every formula over the column inherits
  the error.

- **The Analysis tab stopped walking the reports folder every four
  seconds.** Its refresh called `Path.resolve()` — a filesystem call — once
  per loaded run plus once per sidecar found, on the GUI thread, every tick;
  on a folder of a few hundred sweeps, or any destination on a network
  share, that is a stutter with no cause visible on screen. It now skips the
  walk entirely unless the folder's stamp changed, and identifies runs
  without touching the disk.

- **Fix-all can be interrupted by closing the window.** It runs its netsh
  calls on the GUI thread with `processEvents()` between them, so a close
  request arrives *inside* the loop; it now stops at the next boundary
  instead of continuing to drive netsh against a widget being torn down.

### Security

- The updater's two metadata reads (the release JSON and the `.sha256`
  sidecar) are bounded at 4 MiB instead of reading whatever arrives. Not a
  defence against a compromised GitHub — the SHA-256 gate is what guards the
  bundle — but against the request landing on a captive portal or a
  misconfigured mirror.

### Changed

- `fping.interval_ms` values below ~16 all produce the same rate on the
  wire. The setting is unchanged and still honoured exactly from 16 ms
  upward; it simply buys no extra resolution below that, and the Help tab's
  fping reference now says so.

## [0.5.1] - 2026-08-18

### Fixed
- **The Multi-Client live log no longer stutters.** Lines do not arrive
  evenly: one iperf3 interval event renders to one row per stream plus a
  SUM row, so a 5-client run delivered 6 lines back to back once a second
  and a 30-client run delivered 31. Appended one at a time, each was its
  own scroll and repaint — the pane stepped through 7 distinct scroll
  positions a second at 5 clients and 32 at 30, which reads as a staircase
  rather than a scroll. Lines are now written in one insert per 100 ms
  tick, so the pane moves once however many arrived together.
- **The "Generated by PingPair" line now closes the report instead of
  sitting in the middle of it.** Every saved sweep embeds an Analysis
  appendix, and the attribution was written before it — so a .docx read
  "Generated by PingPair 0.1.0" and then opened a fresh "Analysis
  appendix" heading underneath. Corrected in the .docx, .pdf and .txt
  writers, for both single- and multi-segment sweeps.
- **Word documents are A4, like the PDFs of the same run already were.**
  python-docx defaults to US Letter (216 x 279 mm) and nothing overrode
  it, so each run produced a Letter .docx beside an A4 .pdf — a mismatch
  that shows the moment either is printed.
- **The multi-client workbook's Packet Loss column stays numeric.** A
  loss below 0.005 % is reported as "<0.01" so it cannot be mistaken for
  a clean run; in a spreadsheet that put a text cell in a numeric column,
  and Excel silently excludes text from AVERAGE and from charts. The cell
  now holds the true value with a number format that still displays
  "<0.01".
- **The multi-client sidecar's config snapshot describes the run it is
  filed with.** The snapshot came from the saved profile, so a 5-client
  run saved a file reading `clients_requested: 5` at the top and
  `cfg_snapshot.multi_client.clients: 30` below it.

## [0.5.0] - 2026-08-18

### Added
- **The Multi-Client tab has a live log.** Until now the tab went silent
  for the length of a run and the only way to watch a multi-client test
  happen was to sit at the server's own terminal — the per-second
  throughput rows were being printed there and nowhere else. They now
  stream into a pane on the client desktop, with a one-second latency
  summary from fping beside them so a spike can be read against the
  throughput row from the same second. The Single-Client tab has always
  had a live log; this closes the gap.

  fping and iperf3 do not run at comparable rates — fping probes about
  sixty times a second where iperf3 reports once — so the log summarises
  each second of replies into one line carrying the count and the
  min/avg/max round trip. Passed through raw (measured: 418 fping lines
  to 21 from iperf3 on a four-second run) every throughput row would be
  pushed off the pane before the next arrived, and the log would contain
  what you came for without ever showing it.

  Mechanically, iperf3 is now asked for `--json-stream` rather than
  `--json`. Both carry the `end.streams[]` block the per-client table is
  built from, but `--json` withholds every byte until the process exits.
  The runner folds the line events back into the `--json` document the
  parsers already read, so nothing downstream of it knows the difference
  and the measurement is unchanged.
- **Saving a multi-client report shows a busy indicator.** Writing five
  formats took long enough that the click looked like it had done
  nothing. The sweep tab has shown a modal "Saving report…" since it
  gained one; Multi-Client now does too, and it comes down before any
  success or failure dialog can open behind it.

### Fixed
- **The workbook's headers stopped losing their units.** Sizing a column
  to the header's longest word wrapped `Minimum Latency (msec)` onto
  three lines inside a row pinned to two, which cut off the `(msec)`.
  Headers keep the line break the shared constants already carry, and
  each column is sized to its longest line.
- **The live log leaves room for its own scrollbar.** It does not wrap,
  so the horizontal scrollbar sits inside the pane and was covering the
  newest line — the only one anybody is watching.
- **A failed run no longer signs off by saying it finished.** iperf3
  emits an empty `end` event straight after an error one, and the log
  was announcing "test finished — collecting the per-client summary" for
  it. No summary ever arrived.
- **An aborted run keeps iperf3's own words.** Reassembling a truncated
  stream produces valid JSON with an empty summary block, which reaches
  a different error path than truncated text did — one that dropped the
  stderr line saying why the run died.
- **The multi-client PDF stopped breaking its own tables.** The cover's
  run-info table was free to split wherever the page ran out, which
  stranded its last three rows — Client capacity, fping, iperf3 — alone
  on a page of their own, under nothing and above nothing. Every section
  is now one block: heading, intro and table travel together, and a
  five-client report is two pages where it was three.
- **The multi-client PDF's tables are centred and fill the page.** They
  were pinned to the left margin of a landscape page a seven-column
  table covered half of. The page is portrait now, matching the .docx it
  is usually read beside; headers wrap onto two lines as they do
  everywhere else, rows are banded, and the totals row is shaded.
- **Every multi-client document names the build that wrote it.** The
  .docx and .pdf carried no footer at all — a test record that cannot
  say which version measured it is the one thing it must never be. Both
  now end with the same "Generated by PingPair <version> ·
  www.pingpair.app" line every other PingPair document carries.
- **The five formats agree on their dress, not just their numbers.** The
  text report drew its own 78-column left-aligned band with the raw URL
  and no footer; it now uses the sweep report's centred header and
  footer helpers. The workbook opened with a bold string; it now opens
  with the same brand band — logo, two-tone wordmark, version, clickable
  site link — as the sweep's.
- **The workbook's grids are usable.** Header rows freeze, so a
  thirty-client table no longer scrolls its own headings away; numbers
  carry the format their column deserves, so a cell that reads `0.00` in
  the .docx no longer reads `0` in Excel; and columns are sized to their
  contents instead of a flat sixteen characters that truncated
  "Maximum Latency (msec)".
- **The text report's numeric columns line up.** Every column was
  left-justified, which put the decimal point in a different place on
  every row and made a column of latencies unscannable. Numbers are
  right-aligned now, labels stay left, and no row carries trailing
  padding.

## [0.4.5] - 2026-08-18

### Fixed
- **A dead server is reported once again, not twice.** 0.4.3 moved the
  one-second iperf3 test ahead of the plain port probe, and took the
  sequence's early exit with it. A server whose first port refused was then
  swept for the whole listener range anyway — up to twenty more seconds
  spent restating the red row directly above it, which is exactly the
  "three red pills for one cable" the check order exists to prevent.
- **The connectivity check stops provoking the very error 0.4.3 removed.**
  On that same path the range sweep re-probed the port the probe had just
  reported, so a check against a half-open server left *two* `unable to
  receive cookie` lines in the customer's log where 0.4.3 had promised
  fewer. The base port is now probed at most once, whatever the outcome.
- **"Last sweep" can no longer name the oldest run on disk.** Saved sweeps
  were ordered by file modification time alone, so runs written in the same
  burst — or a Reports folder that had been copied, restored or robocopied,
  which rewrites every timestamp at once — came back in an order the
  filesystem chose. Whichever landed first was then captioned "Last sweep"
  and offered to **Save report now**. The run's own name breaks the tie, so
  the newest run is the newest run, on every launch. The Analysis tab's run
  list is sorted by the same rule; it is now literally the same code.

### Changed
- **The shipped screenshots are current, and reproducible.** The Multi-Client
  figures still showed the pre-0.4.0 command layout, and the Config figures
  had never matched the input hints that shipped alongside them. Separately,
  the capture harness was writing its own randomly-named temporary directory
  into the documented "Destination folder", so three images changed on every
  capture no matter what the app did — hiding real drift in the noise and
  publishing a path no user will ever have. Two captures of unchanged code
  are now byte-identical apart from the Server event log's clock.

## [0.4.4] - 2026-08-18

### Fixed
- **A Multi-Client run now ends the moment the far end does.** Stopping the
  server mid-test was detected immediately by iperf3 but not *reported* until
  the run's remaining ping traffic had finished — so killing the server nine
  seconds into a thirty-second test left the Client showing "Running…" for
  another forty. The run is now abandoned as soon as iperf3 reports a
  failure, instead of waiting out a ping series describing a test that is no
  longer happening.
- **A lost cable is detected in about a second.** A physical disconnect sends
  no close of any kind and a UDP sender keeps transmitting regardless, so
  iperf3 can take minutes to notice one. The run now watches the local
  adapter's carrier alongside iperf3 — the same signal the 20-case sweep
  uses — and reports the lost link by name rather than as a downstream iperf3
  error. A run the operator stopped is still never reported as a cable fault.

## [0.4.3] - 2026-08-18

### Changed
- **A successful connectivity check no longer leaves an error in the server's
  log.** *iperf3 port open* used to open a plain TCP connection and abandon
  it, which made the server print `unable to receive cookie at server: Bad
  file descriptor` — in red, on the customer's machine — every single time.
  The result is now concluded from the one-second test instead, which is
  stronger evidence anyway: it proves the thing on the port really is iperf3,
  not merely that something accepts connections. The bare probe still runs
  when that test fails, because it is the only way to separate "nothing is
  listening" from "something is listening but it is not iperf3" — so the
  message now appears only beside a check that already went red. A
  multi-listener sweep also skips the port the test already proved.

## [0.4.2] - 2026-08-18

### Fixed
- **The Multi-Client page no longer jumps when you click Run or Save.**
  Both buttons disable themselves, Qt hands focus to the next control when
  that happens, and the scrolling page followed it — throwing the view
  roughly 400 px away from the button just clicked. The page now holds its
  position, and the read-only command panes are out of the tab order, where
  they never belonged.
- **Saving from the post-run dialog no longer raises a second dialog.**
  Choosing *Save* was answered with a *Report saved* box on top of it. The
  status line reports the outcome instead, matching the Single-Client sweep.
  The manual *Save report…* button still confirms, since no dialog precedes
  it, and failures are still modal everywhere.

## [0.4.1] - 2026-08-18

### Fixed
- **A finished Multi-Client run now asks where to save it.** With Auto-save
  off, the run simply sat on screen and had to be rescued with the *Save
  report…* button — contradicting the Save Options tab's own description of
  the setting, which promises a prompt after each test. The Single-Client
  save dialog is now shared by both run modes, including its *Don't ask me in
  the future* option.
- **The per-client results table no longer clips its rows.** At five clients
  the last row was sliced through the middle by the widget edge, while the
  Ping table below it kept space it had no rows to fill. Both tables are now
  sized to what they hold; past twelve clients the table scrolls.
- **The server-command blocks are readable and unambiguous.** Each *Copy*
  button now sits against the command it copies instead of out at the right
  margin, the command text is larger, every block is the same width, and a
  long line is no longer hidden behind a scrollbar drawn over it.

## [0.4.0] - 2026-08-18

### Changed
- **Reports open with a cover page.** The branding block and the run's
  identifying facts have page one to themselves in Word and PDF; the
  measurements start overleaf. Related tables now stay on one page where they
  fit, and a section heading can no longer be stranded at the foot of a page
  with its table on the next.
- **The PingPair version is named under the wordmark**, in every report format,
  instead of as a row inside the run-information table.
- **Threshold fields on the Config tab hint instead of pre-filling.** An
  unticked limit shows a muted `0.00` you type straight over, rather than a
  real zero you had to select and delete first. Ticking a limit shows its value
  literally, so an armed `0` still reads as the limit it is.
- **The Server no longer reports a finished sweep as a disconnect.** When the
  Client closes the control channel at the end of a run — which it always does
  — the Server's panel says the sweep finished, instead of "(disconnected)".

### Fixed
- **Sub-1 % ping loss no longer reports as zero.** fping rounds its own loss
  figure to a whole percent, so a Multi-Client run that lost 7 of 3,000 pings
  showed `3,000 sent / 2,993 received / 0.00 %` — three numbers that cannot all
  be true. Ping loss is now computed from the sent and received counts, in the
  table and in every saved report. The 20-case sweep was never affected: it
  takes its loss figure from iperf3, not from fping.
- **Saved test-plan profiles survive an update.** They were written inside the
  installation's `_internal` folder, which an in-app update replaces wholesale
  — so updating deleted them. Profiles now live in a `Configs` folder beside
  `PingPair.exe`, next to `Reports`; the update explicitly skips both, and any
  profiles left in the old location are moved across on the next launch.

## [0.3.0] - 2026-08-08

### Added
- **Multi-Client tab** — drive many simulated clients at once from this laptop
  against a single server, to see how the server's LAN side behaves under
  realistic multi-workstation load. One manually parameterised test case, a
  per-client results table, and a live capacity budget that tells you whether
  this machine can actually generate the load you asked for (and blocks the run
  if it can't). The server needs no PingPair — pick your Linux distribution and
  copy the generated commands.
- **Reference values** — set threshold values for throughput, jitter, packet
  loss and latency, and every result row is judged **PASS / MARGINAL / FAIL /
  NOT EVALUATED**. Reports gain a verdict banner, reference columns beside the
  results, the reference table itself, and an exceptions table listing only the
  rows that breached. Throughput limits can be a percentage of each case's
  offered bandwidth, which is the only thing that means anything across a
  10→90 Mbps sweep. Ships with a standards-backed default profile (ITU-T
  G.114 / Y.1541).
- **Threshold lines on the Analysis charts** when every selected run was judged
  against the same reference.
- **CSV export** of results, for spreadsheets and scripts.
- **Saved profiles** now carry the network settings, both run modes and the
  thresholds — a site's whole test setup in one file, with a one-click picker
  on the Config tab.
- **Help gained two sections** — *Multi-Client* and *Reference values* — plus
  refreshed screenshots throughout, matching the current interface.

### Changed
- The **Run** tab is now **Single-Client**, beside the new Multi-Client tab.
- The Config tab serves both run modes through a selector that follows the
  active run tab, and its layout was reworked into a single scrolling column.

### Fixed
- Config tab: overlapping toolbar controls, a clipped caption, and a group
  title colliding with the panel below it at smaller window sizes.

## [0.2.4] - 2026-06-26

### Changed
- Maintenance release — no functional changes from 0.2.3. Marks the updater
  fixes (0.2.2 certificate trust, 0.2.3 install/swap) as verified stable on a
  clean install, and validates the in-app update path 0.2.3 → 0.2.4.

## [0.2.3] - 2026-06-25

### Fixed
- **In-app updates now install correctly.** After downloading an update and
  confirming the restart, the app could close and reopen on the *same* version
  — the update silently didn't apply. The background updater no longer locks
  itself out of its own install step, so the new version is installed and
  launched as expected.

## [0.2.2] - 2026-06-25

### Fixed
- **Update check now works on fresh Windows machines.** "Check for updates"
  could fail with "Couldn't reach GitHub" / a TLS certificate error
  (`CERTIFICATE_VERIFY_FAILED`) on a newly set-up Windows PC or VM whose
  certificate store hadn't yet downloaded GitHub's root CA. PingPair now ships
  its own trusted CA bundle, so the update check verifies correctly regardless
  of the machine's certificate-store state — no more one-time browser/`curl`
  workaround.

## [0.2.1] - 2026-06-25

### Fixed
- Removed an erroneous "you are running the self-updated build — the updater
  worked!" banner that appeared on the About tab.
- The Excel **comparison** export now leaves a 100%-loss case's latency cells
  blank — consistent with the Word/PDF/TXT reports — instead of writing a
  `nan` value that some Excel versions flagged as a corrupt workbook.
- Hardened report generation against rare failures: a branded-header glitch can
  no longer abort a whole report, and a 100%-loss case no longer skews the
  per-case analysis charts.

## [0.2.0] - 2026-06-25

### Changed
- Report headers are now fully branded across every format. Each Word, PDF,
  TXT, and Excel report — single-sweep and Analysis comparison alike — now
  leads with the PingPair logo, a two-tone "PingPair" wordmark, and a
  clickable www.pingpair.app link above the title, with a matching site link
  in the footer.

### Fixed
- The Analysis tab's "Loaded runs" list no longer clips or overlaps the run
  entries on higher-DPI displays. The list now fills its panel, and transient
  load/parse messages appear in the main-window status bar instead of a
  cramped in-pane label.

## [0.1.0] - 2026-06-09

### Added
- Automated 20-case Server/Client LAN sweep (fping + iperf3) with Word /
  Excel / PDF / TXT reports and a JSON sidecar per run.
- Setup prerequisite checker with one-click fixes, role auto-detect, Config
  test-plan editor, Analysis comparison/diff tab, Help guide, and theming.
- **In-app updater (Feature 6).** About → Updates: "Check for updates"
  (manual), an every-launch update reminder with a "Don't remind me again"
  opt-out, and "Download & install" that downloads the new build from the
  GitHub release, verifies its SHA-256, swaps the install, and relaunches.
  Cancel button for an in-flight download; live speed/ETA readout.
- About tab reorganized into four cards (About / Updates / Credits & License /
  Diagnostics).
- The PingPair logo now appears in the header of every Word and PDF report —
  single-sweep, multi-segment, and the Analysis comparison exports.
- Packaging: top-level `LICENSE`, expanded `THIRD_PARTY_LICENSES.md`, and this
  changelog.

### Changed
- Download streamed in 1 MiB chunks (was 256 KiB) for faster transfer.
- The Analysis tab's **Export comparison report** now writes a single
  self-contained folder (`<name>/` plus `<name>/Analysis_Images/`) with
  consistently sized wide charts.
- A sweep is now blocked while Wi-Fi is connected to the test subnet (it would
  otherwise corrupt the measurement), and the Ethernet adapter is reverted to
  DHCP when the app closes.

### Security
- Update download now refuses an `https`→`http` redirect downgrade (strict-HTTPS
  opener), in addition to the existing mandatory SHA-256 check. The release
  bundle remains **unsigned** for v1 — HTTPS + SHA-256 is the integrity story;
  code-signing is a documented post-v1 item.
- All elevated system-tool calls (`netsh` / `ping` / `icacls` / `cmd`) are now
  invoked by absolute `%SystemRoot%\System32` path, removing a PATH/cwd
  binary-planting privilege-escalation surface.
- The Setup-tab NIC override is validated as an IPv4 literal before it reaches
  `netsh`; the report filename pattern is sanitized so it can't write outside
  the Reports folder.

### Fixed
- Self-update now actually applies and relaunches: the swap helper no longer
  uses `timeout` (which fails with no console); it uses `ping`-based waits,
  logs to a file, checks robocopy's exit code, and runs in its own console.
- Closing the window mid-download no longer freezes the app.
- A 100%-loss test case no longer renders the literal text `nan` in the latency
  columns (Word / PDF / TXT), writes a malformed `NaN` token into the JSON
  sidecar, or skews the summary statistics — those latencies now show as "—".
- The Analysis tab's **Export comparison report** now works in every format (it
  previously failed with an internal error for all formats).
- iperf3 results that report a connection error are now recorded as a failed
  case instead of a misleading 0 Mbps measurement.
- The server no longer stalls ~10 seconds (leaving an orphaned iperf3 process)
  when a client disconnects mid-case.
- "Reset to defaults" on the Save Options tab now restores Word + Excel only
  (the documented default), instead of also turning PDF and TXT on.
- The Analysis Diff tab's hint banner is now readable on the Light theme.

[Unreleased]: https://github.com/mhmd2520/Linkproven/compare/v3.1.5...HEAD
[3.1.5]: https://github.com/mhmd2520/Linkproven/compare/v3.1.4...v3.1.5
[3.1.4]: https://github.com/mhmd2520/Linkproven/compare/v3.1.3...v3.1.4
[3.1.3]: https://github.com/mhmd2520/Linkproven/compare/v3.1.2...v3.1.3
[3.1.2]: https://github.com/mhmd2520/Linkproven/compare/v3.1.1...v3.1.2
[3.1.1]: https://github.com/mhmd2520/Linkproven/compare/v3.1.0...v3.1.1
[3.1.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v3.1.0
[3.0.2]: https://github.com/mhmd2520/Linkproven/releases/tag/v3.0.2
[3.0.1]: https://github.com/mhmd2520/Linkproven/releases/tag/v3.0.1
[3.0.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v3.0.0
[2.7.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.7.0
[2.6.1]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.6.1
[2.6.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.6.0
[2.5.2]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.5.2
[2.5.1]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.5.1
[2.5.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.5.0
[2.4.2]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.4.2
[2.4.1]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.4.1
[2.3.9]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.9
[2.3.8]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.8
[2.3.7]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.7
[2.3.6]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.6
[2.3.5]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.5
[2.3.4]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.4
[2.3.3]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.3
[2.3.2]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.2
[2.3.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.3.0
[2.2.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.2.0
[2.1.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.1.0
[2.0.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v2.0.0
[1.7.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.7.0
[1.6.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.6.0
[1.5.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.5.0
[1.4.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.4.0
[1.3.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.3.0
[1.2.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.2.0
[1.1.7]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.1.7
[1.1.6]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.1.6
[1.1.5]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.1.5
[1.0.0]: https://github.com/mhmd2520/Linkproven/releases/tag/v1.0.0
[0.6.3]: https://github.com/mhmd2520/PingPair/releases/tag/v0.6.3
[0.6.2]: https://github.com/mhmd2520/PingPair/releases/tag/v0.6.2
[0.6.1]: https://github.com/mhmd2520/PingPair/releases/tag/v0.6.1
[0.6.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.6.0
[0.5.1]: https://github.com/mhmd2520/PingPair/releases/tag/v0.5.1
[0.5.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.5.0
[0.4.5]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.5
[0.4.4]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.4
[0.4.3]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.3
[0.4.2]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.2
[0.4.1]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.1
[0.4.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.4.0
[0.3.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.3.0
[0.2.4]: https://github.com/mhmd2520/PingPair/releases/tag/v0.2.4
[0.2.3]: https://github.com/mhmd2520/PingPair/releases/tag/v0.2.3
[0.2.2]: https://github.com/mhmd2520/PingPair/releases/tag/v0.2.2
[0.2.1]: https://github.com/mhmd2520/PingPair/releases/tag/v0.2.1
[0.2.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.2.0
[0.1.0]: https://github.com/mhmd2520/PingPair/releases/tag/v0.1.0
