**English** | [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/CHANGES.tr.md)

# What's new in Spark

## 0.5.6 (28 December 2026)

This version updates Spark's window and its background service, and brings a new installer.

### Cafes

- **A graphics card that starts a little late.** On some PCs Windows starts the graphics card a minute or two after
  Spark's first look. Spark then went on saying "no driver" for up to 18 minutes, although the card already worked. It
  now shows what is true. Nothing else changes for these PCs, and Spark installs no driver because of this.
- **The café server's page keeps up.** It goes on reading the server's state after an error, where it could stand still
  until Spark was restarted. "Change disk" and "Change account" now look like the buttons they are.

### New installs

- **New installs say Spark everywhere.** The folder is `C:\Program Files\Kinesis Spark`, and the background service and
  its Windows account have Spark's name too. A PC that already has Spark changes nothing: it keeps its folder
  ("Dynamo"), its settings and its node, and takes every update as before.
- **CafePlus, only for a new Windows image.** Spark shows two new lines for the register. They work on your old and new
  images alike, so you can replace the old ones at any time.
- **A list of allowed programs by folder**, in your antivirus or café program, names `C:\Program Files\Dynamo`. For a new
  install add `C:\Program Files\Kinesis Spark` too, or allow programs signed by Kinesis Network Inc.
- **On a Windows image that you set up new with 0.5.6, use only setup files of 0.5.6 or later from then on**, also if
  you have uninstalled Spark there. An older setup file does not find your café's settings, which stay in the new
  folder, and your PCs would join your account a second time, as new ones. Delete older setup files you kept.

### Everyone

- **A Spark window that stopped working comes back.** In rare cases the window still looked right, but its buttons did
  nothing until Spark was restarted. Now it is enough to close the window and open it again. If a setup step is running
  at that moment, the window waits until the step has ended. A window that works keeps what you typed.

## 0.5.5 (28 December 2026)

This version updates Spark's window and its background service, and brings a new installer.

### Cafes

- **The Windows image no longer holds a Linux.** Spark's Linux part now runs only from the game disk. That keeps the image
  smaller, and a new version of the Linux part reaches every PC without a change to the image. For a new setup, set up
  Spark on the café's server first.
- **Is your image already set up? You don't have to do anything.** If your PCs already use Linux from the game disk, they
  go on with it, and the old Linux in the image is no longer used. If they don't, everything stays as it is until you set
  up the image the next time.
- **When Linux can't start, Spark says why and keeps trying.** As soon as the game disk is back, Spark goes on by itself.
- **The image can be saved again without a detour.** Setup tests Linux on the PC before you save, and tells you whether a
  problem is on the PC or on the game disk.
- **A graphics card that Windows can't run.** Sometimes the café software loads the NVIDIA driver only in part. Spark now
  notices that and doesn't start work on that card. On images set up with this version, it also tries once to install the
  driver again when the PC is free.
- **Spark starts later, not in the middle of a game.** In rare cases Spark could take a PC for free at the moment its own
  pause ended, although a customer was playing. That is fixed.
- **Spark on the café's server updates its own window.** This happens about a day after a release, when nobody is using the
  window. The server is not restarted.
- **Getting ready: restart from Kinesis.** Besides starting and shutting down, Kinesis will be able to restart a café PC.
  When a person asks for it, half a minute at the lock screen is enough, so a customer's pause can end that way. Spark still refuses
  while a session is open, while somebody uses the PC and while a rented app runs. This is not active until Kinesis
  switches its side on.

### Home PCs

- **Setup tells you at once when Windows is too old.** Spark needs Windows 10 version 2004 (build 19041) or newer. On an
  older one, setup used to change Windows first and then stop with an error. Now it says so on the first screen and
  changes nothing. A PC that already runs Spark is not affected.

### Everyone

- **One fault no longer stops all of Spark.** When a part of Spark's background service fails, that part starts again by
  itself and the rest goes on. A fault that could stop the whole service now and then is fixed.
- **Spark is called Spark.** In Task Manager, in Windows' lists and in messages you now read "Spark" where it said
  "Dynamo". Nothing else changes: the folders stay where they are.

## 0.5.4 (27 December 2026)

This version updates Spark's window and its background service, and brings a new installer.

### Cafes

- **EveryCafe: Spark stays off during every kind of session.** EveryCafe marks some sessions differently, most likely
  those with a fixed length. Spark took such a PC for a free one and could work while a customer was playing. Now every
  open session keeps Spark off, and only EveryCafe closing the session makes the PC free again.
- **Setup no longer breaks off while Windows is working.** To run Spark, setup turns on a part of Windows. On some PCs
  Windows needs more than 5 minutes for it, and Spark stopped it then. Now Windows gets the time it needs, and the
  screen shows that it is still working, also when Windows is repairing its own files.
- **Every step in view.** Checking the PC, the Windows part, WSL, the restart and Spark's Linux part each have their own
  line. Downloads show how much has arrived, how fast it goes and how long is left. The moving signs really move now.
- **Faster downloads where one connection is slow.** Setup tries several connections for WSL and keeps them only when
  they help. A download that breaks off goes on where it stopped.
- **Setup says it when a Windows image can't be used.** On some images Windows' own files are damaged. Windows then says
  that the part is on although its files are missing. Setup now checks the files themselves, before it downloads WSL,
  and tells you to use another image and not to save this one.
- **Windows updates turned off in your image?** That is usually no problem. Only when Windows could not get its files for
  that reason does setup ask you to turn updates on. It tells you when you can turn them off again, before you save.
  Spark never changes your update settings itself.
- **No more restart after restart.** On some images Windows turns that part off again while the PC restarts. Setup now
  says so instead of asking for the next restart.
- **Setup notices a PC that does not keep its changes** over the restart, and stops there.
- **Setup tries again by itself, and stops when that does not help.** After three equal failures you see one plain page:
  what happened, this PC's name, the version, the time and a code. A photo of it is enough for us to help.
- **Linux from the game disk starts without internet too.** When a PC can't ask whether Kinesis' certificate was revoked,
  Spark now starts it after a minute. Everything else about the signature must still be right.
- **Spark stops without a long wait.** Since 0.5.2, Spark on a café PC could in rare cases take 30 seconds to stop. That is
  fixed.
- **A full disk on the server.** Once there is room again, Spark goes on at its next look, without waiting for hours.
- **The server page says what it knows.** When Spark's service on the server is not running, the page says just that. The
  CafePlus settings stay on the page, so you can copy them again.
- **A server that was a café PC before.** Spark's window opens there again, with its shortcuts, and the old café PC part
  stays off. If somebody chooses **Café server** on a café PC by mistake, setup says so before the image is saved.
- **Getting ready: PCs started and shut down from Kinesis.** Kinesis can start a café PC, or shut it down when Spark is
  sure that nobody uses it; this is not active until Kinesis switches its side on.

### Home PCs

- **Uninstalling removes the last trace.** Windows no longer tries to start Spark at sign-in after you removed it.

### Everyone

- **The icon by the clock says only what is true.** Its menu offers what works on this PC right now, and Spark's window
  shows no pause or schedule on a PC that has none.
- **Setup closes Spark by itself.** Installing, updating and uninstalling no longer stop at a Windows question about
  files in use because Spark's window is open. If you cancel the setup, or it fails, Spark comes back.
- **Fewer names in the logs.** In the logs a PC sends to Kinesis, the name of your own Windows folder is taken out of
  a path wherever Spark recognizes it.

## 0.5.3 (25 December 2026)

### Cafes

- **The server page shows how Spark is doing.** Open Spark on the server again and the first line says whether
  everything is up to date. Below it are the version, the disk and the account, with the buttons to change them.
- **Red only when you are needed.** A download that breaks off is shown as paused, with about when it goes on. A red line
  means there is something for you to do, for example a disk that is full.
- **Only disks you can use.** Setup no longer lists hidden disks or disks that are too small for Spark. A game disk that
  is full is still shown, with the reason.
- **Café server on a PC that was a café PC before.** On a PC with settings left from an earlier cafe setup, the café PC
  was the only choice. You can now choose **Café server** there too.
- **A second Windows image.** The button **Set up another image** is gone. Use the download link on the server page
  instead.

### Everyone

- **Setup works where Windows refuses the approval without asking.** On some PCs Windows turned Spark down before anyone
  could press **Yes**, and setup stopped there. When Spark already runs as an administrator, it now goes on. When it
  can't, it says what to do.
- **Spark really opens by itself** when the installer is done. In 0.5.2 the installer waited for you to press **Launch**.
- **Connecting is simpler.** Click the address on the screen to open it on this PC, or use the copy button next to it to
  send the link to someone else.

## 0.5.2 (24 December 2026)

### Cafes

- **Set up Spark on your server first.** You run the installer on the server, connect your account and choose the disk
  your PCs open their games from. Then you set up one PC in super mode and save the image. The server passes the
  connection to your account on to the PCs.
- **One installer for every PC.** The server, the PC in super mode and a PC with its own Windows use the same file.
  Spark's first screen asks **Where are you installing Spark?** and shows what it found on this PC.
- **Connect with your phone.** Scan the QR code on the screen, sign in and click **Connect**. If the account belongs to
  someone who is not there, click **Copy link** and send it to them.
- **Much less to do on the café PC.** The server puts **Kinesis\Spark Setup** on the game disk, so there is nothing to
  download or copy over. Three short screens replace the long setup, and the disk you chose on the server is already
  selected.
- **Spark updates without changing the image.** The server downloads each new version, tries it itself and puts it on
  the game disk. Your PCs take it at their next restart.
- **Spark's Linux part comes from the game disk too.** Its updates now arrive through the server as well, so you do not
  save the image again for them. The image keeps its own copy for a PC that can't use the one on the game disk.
- **Already have Spark? Install over it.** Never uninstall first. Run the new installer on the server, then on one PC in
  super mode, and your PCs keep their places in your account. Setup also removes old files that earlier versions left in
  the image. Until you do this, your PCs go on as before.
- **A clear moment to save.** **Save the image** appears only when the image is ready, with the steps for your diskless
  system. Before that, Spark says not to save yet.
- **Restarts during setup.** When Windows needs a restart, Spark waits for your cafe program to start, then opens by
  itself and goes on. If a restart can't solve the problem, Spark says so instead of asking for another one.

### Home PCs

- **Connect with your phone** by scanning a QR code, or open the page on the PC as before.

### Everyone

- **Spark opens by itself** when the installer is done.
- **Crash reports.** If Spark's window crashes, Kinesis receives a short report about the error, so we can fix it. Your
  user name, tokens, email addresses and folder names are taken out first.

## 0.5.1 (23 December 2026)

A small update of Spark's background service. The installer stayed at 0.5.0.

### Cafes

- **No false warning on a cafe's server.** Spark's status on the server could report a missing Windows task that was
  in fact there.

## 0.5.0 (19 December 2026)

### Cafes

- **First version of Spark on the cafe's server.** The server downloads new Spark versions and your PCs start them from
  a shared disk, so an update needs no change to the image. If a PC can't use the shared disk, it starts the Spark in the
  image. Nothing changes in a cafe that has not set this up.
- **CCBoot (NetCafem): the right graphics driver.** Spark could pick the wrong part of the driver package on some PCs,
  and their graphics card could not be used. It now installs the part made for the card in the PC.
- **Less copying at startup.** Spark copies only the driver files the PC's card needs, once per start.
- **Setup waits for Spark's own installation.** If Spark is not completely installed, setup says so and starts nothing.
  If Windows is busy with another installation, setup waits for it.

## 0.4.28 (17 December 2026)

### Cafes

- **CCBoot: Spark reads the new CCBoot client's log again, so customer boots are confirmed and edit boots refused.**
  Since 28 Nov 2026 the CCBoot client writes its log in a new format, and Spark found no boot in it. Spark now
  reads both the old and the new format.
- **Internal change only.** Cafe PCs now ask Kinesis's portal for a setting they used to receive from Spark's telemetry
  server. Nothing changes on the PCs: the setting stays switched off unless Kinesis switches it on for a test.
- **Never during an image edit.** That setting never acts while the cafe image is being edited, and Spark leaves none
  of its files in a saved image.

## 0.4.27 (16 December 2026)

### Cafes

- **NetZone NxD: the driver folder link is read correctly.** 0.4.26 still could not follow NxD's driver folder link:
  the standard way Windows programs read such a link cut the start off NxD's path, so Spark reported "link not followed".
  Spark now reads the link exactly as Windows stores it, checked on a real link of the same kind, in the boot task and in
  venue setup / doctor.
- **NetZone NxD: an honest status instead of a failing install, where NxD supplies the driver.** Some NxD images get
  the NVIDIA driver from NxD's own `B:` drive through that link. That folder is a trimmed copy Windows cannot install
  from, and Spark has not yet found a proven way to give that driver to its Linux environment. Until it has, those PCs
  work CPU-only and say so plainly ("not usable in Linux yet"); Spark installs nothing and does not treat this as a lost
  GPU, so it never restarts these PCs for it. NxD images that carry the NVIDIA driver installed the normal way are not
  affected: there Spark needs to install nothing (`DRV_NOT_NEEDED`) and the GPU works in Linux, as in 0.4.26.
- **CCBoot: an image update no longer waits forever where Spark cannot read the boot type.** At a cafe whose CCBoot log
  gives Spark no answer about the boot, the technician's own session counted as a customer's, Spark did not read its
  Linux environment, and **Update this image** waited on "Linux environment" without end. The update now reads it and
  goes on. Never uninstall Spark in the image to get an update through: the uninstall removes the Linux environment.
  Install the new version over the old one.
- **CCBoot: the update also builds a Linux environment there, under the technician's own cafe session.** Where the edit
  boot cannot be confirmed, the cafe session open on the edit PC still counted as a customer's when the Linux environment
  had to be set up (a new image, or one whose Linux environment an uninstall removed), so setup waited at "occupied".
  Now, while venue setup itself runs in this boot, Spark keeps the Linux environment up for that setup only; the PC still
  takes no work, and as soon as setup ends (within about 80 seconds if it crashes) the occupancy applies again. Customer
  PCs and leftovers from an earlier boot keep today's behaviour. When setup does wait, the screen says the cafe session
  is open and that locking the PC in the cafe software lets setup continue.

## 0.4.26 (14 December 2026)

### Cafes

- **NetZone NxD: the graphics driver is installed again.** Spark 0.4.25 did not recognise the folder link NxD makes for
  its NVIDIA driver (NxD writes it as a disk device path, not a drive letter), so it said there was nothing to install
  and the GPU stayed unusable in Spark's Linux environment. Spark now follows that link to NxD's `B:` drive and installs
  NVIDIA's driver from exactly the folder Windows loaded, still only at confirmed customer (normal-mode) boots. If the
  link cannot be followed, Spark says so plainly instead of "not needed".

## 0.4.25 (14 December 2026)

### Cafes

- **NetZone NxD ("NXT") diskless cafes are supported.** Spark 0.4.24 called a PC that boots from NetZone NxD "a normal
  PC" on the first page of the diskless venue setup and kept Continue off, because NxD's virtual disk says it is an
  NVMe disk. Spark now recognises NxD's disk and NxD itself, and reads NxD's own answer for every boot: **super mode**
  (the image being edited) or **normal mode** (a customer's boot). A PC counts as a customer's PC only when NxD's mode
  value says normal mode and NxD's own boot steps agree, read twice to be sure; when NxD does not say so clearly, Spark
  does not start mining on that PC for the boot and reports why, so a super-mode boot never runs as a customer's PC.
- **The graphics driver on NxD.** NxD gives every PC its NVIDIA driver at each boot, in a form Spark's Linux environment
  cannot use. As on LingWo CCBoot, Spark installs that driver properly at each customer (normal-mode) boot, once NxD's
  answer is confirmed, and never in super mode, so the driver never ends up in the image.
- CCBoot cafes behave exactly as in 0.4.24.
- **Single cafe PCs can follow the newest Spark.** A cafe PC starts the Spark in the cafe's image at every boot and
  never updates itself. Kinesis can now name single PCs (for a test at one cafe) that install the newest published
  Spark service at every boot instead, while the PC is still held at boot, so nothing changes for a customer, and never
  while the cafe's image is being edited, so the image keeps its own Spark. Kinesis's
  server only says "follow" or "don't follow": the build is always the published release, signed and checked exactly
  as on a home PC, never an older one. Every other cafe PC runs the image's Spark as before. Because a cafe PC forgets
  everything at a restart, a named PC downloads the release (about 12 MB) at each boot. Needs 0.4.25 or later in the
  cafe's image.
- **Two cafe PCs that look alike stay two PCs.** When a new PC's identity at a cafe shares its material with an older
  PC's record there, Kinesis now keeps the two apart and the new PC derives a key of its own, so two PCs never end up
  as one node. Needs 0.4.25 in the cafe's image.
- **Kinesis keeps each organization's venue secret.** A fresh cafe setup now restores the organization's venue secret
  from Kinesis (or makes one and hands it to Kinesis to keep), so a rebuilt image gives its PCs the nodes they already
  had instead of new ones. When Kinesis cannot be asked or refuses the token, setup stops and says why, and changes
  nothing. An update of an image already set up only restores, never makes a new secret.

### Everyone

- **Setup passes on the managers chosen in the Portal.** When the Portal's install command or link names who manages
  the PC, Spark gives that list to the engine when it registers the PC. In a cafe the list comes only from the
  Portal's link.
- **GPU tuning is built in, and off.** This release carries GPU clock and power tuning that Kinesis turns on only for
  PCs it names for a test; on every other PC it does nothing and never touches the graphics card's settings. A single
  test PC named on its own can also be turned on in a cafe whose program does not report customer sessions, once its
  boot has settled; whole cafes and the fleet keep the strict rule.

## 0.4.24 (8 December 2026)

### Cafes

- **Cafe detection is tuned from the Spark Console.** Every setting that decides whether a cafe PC is free or in a
  customer's session (how long Spark waits after the lock screen before starting Linux, what PanCafe's side bar looks
  like at any screen size, the quiet-lock signs, what counts as a customer at the PC, EveryCafe's log timings) is now
  part of the venue catalog the console saves, per cafe program and per cafe. A change reaches running PCs within about
  half an hour, with no new Spark release and no restart. Without a change, every setting keeps the value 0.4.23 used;
  how Spark reads the windows has changed, as the next two points say.
- **The cafe's settings from the first seconds after a restart.** A cafe PC that starts from the cafe's image every time
  (CCBoot, Deep Freeze) used to run for its first minute or more without the cafe's settings, because Spark waited a
  minute before asking for them; at a cafe using the free PanCafe quiet lock, an empty PC showed "Cafe customer" in that
  time and could not earn. Spark now asks as soon as it starts, asks again every 10 seconds until the network is up
  (for up to five minutes), and uses the settings within a few seconds of receiving them.
- **Watching, not only checking.** Spark now reads the cafe program's windows when Windows says one has changed, instead
  of every few seconds. A session opening on a quiet-locked PanCafe is seen as soon as PanCafe changes its lock window,
  if Windows reports that change; this has been tested on a test window of Spark's own, not yet on a real PanCafe, and
  the once-a-second check below covers it if the report does not come. If Windows refuses the watch, Spark reads every
  two seconds, as before.
- **Safety checks under the watching.** While PanCafe's lock screen is up or its quiet lock holds, or Spark cannot see
  PanCafe's windows at all (a Windows prompt or the Windows lock screen in front), which are the times Spark may be
  working, Spark still reads all of PanCafe's windows every 5 seconds even when Windows reports no change, as 0.4.23 did,
  and in the quiet lock it also looks at the lock window's "stay on top" sign every second. So a change Windows does not
  report is seen within about 5 seconds, and a session that PanCafe marks by changing that sign within about a second,
  as in 0.4.23. While a customer's session is open there is no 5-second check: Spark reads PanCafe's windows when
  Windows reports a change (at cafes where Spark reads PanCafe's side bar, a clock there changing can cause a reading up
  to every 5 seconds), and a change missed there can only keep Spark stopped for longer. CafePlus is read again 2 seconds
  after its last reading. Kinesis can switch each check off from the Spark Console once the cafes show that the changes
  always arrive.
- **Which settings each PC runs** is recorded with every cafe reading, so the console's effect can be confirmed from
  telemetry.
- **One node per PC where the PC's hardware id changes at every restart.** On some cafe PCs something rewrites the
  board's serial number or UUID at every boot, so each restart made a new node, used one venue token use and left an
  old card on the Portal. At every start a cafe PC now tells Kinesis's server one-way codes of what it can read about
  itself (its graphics card first, its network cards, its board) and its name, and the server tells it which PC it is,
  so a PC whose serial number changes keeps one node. Each such PC gets one last new node at its first start on this
  version and keeps it. A PC whose ids never changed keeps its node exactly as it is, and so does every home PC. A cafe
  PC whose graphics driver is installed at each start tells the server again once the driver is in. If the server does
  not answer in time, the PC starts as before. Each PC also reports, once per restart, a one-way
  code for each of its hardware ids, so Kinesis can see which one changes without the ids themselves ever leaving the
  PC. The extra nodes such PCs made before this version are grouped back into one PC on Kinesis's side, so each cafe
  PC is counted once.
- **Cafe software lines only where they are needed.** For CafePlus, the setup's cafe step now lists the register steps
  in order: the menu path, which line goes into which box, saving, and what a correct result looks like (a session
  opened from the register stops Spark within about 20 seconds; a lock starts it again within about a minute).
  PanCafe and EveryCafe show no lines: Spark reads their screen or log, and they have nowhere to put them. Cafe
  software Spark does not recognise still gets the lines for a session opening and the PC locking, because without
  them Spark never stops for customers there.
- **The venue token's date explained.** Setup now says what the date beside the token means: new PCs can join with
  this token until then, and PCs that already joined are not affected.
- **A checkbox for a pasted token.** After pasting a venue token, tick **I confirm this token is a 1-year venue token
  created in the venue's own account.** **Continue with this token** stays off until it is ticked. It used to be a
  switch.

### Everyone

- **Hardware-accelerated GPU scheduling (HAGS) is turned on in setup**, at home and in a cafe image, on a PC with an
  NVIDIA graphics card where it is not on already. It takes effect with the restart setup already asks for to turn on
  Windows features, or else at the next restart; setup never restarts the PC just for it.
- **NVIDIA driver 610.62 is no longer warned about.** It was on Spark's list of drivers known to cause trouble, but
  more than 20 cafe PCs run it without problems, so the list is now empty. Spark 0.4.23 and older still show the
  warning for it; it can be ignored.

## 0.4.23 (2 December 2026)

### Cafes

- **Free PanCafe, without reading the side bar.** At the same cafes (switched on per cafe, as in 0.4.22), when
  PanCafe's lock screen disappears at start-up or after a lock and its lock window still shows no session open, the PC
  now counts as free while only the side bar is left. When a customer logs in, that changes within seconds and Spark
  stops; a program opened, a PanCafe notice or menu, or a session shown in the side bar also stops it at once. After a
  restart Spark waits 45 s before starting Linux, as a returning customer's session can take half a minute to come
  back. Everywhere else Spark behaves exactly as in 0.4.22.

## 0.4.22 (2 December 2026)

### Cafes

- **Free PanCafe.** At cafes running the free PanCafe, whose lock window disappears a few seconds after a PC starts (or
  after a remote-desktop session ends) and leaves only PanCafe's side bar, Spark can read the side bar itself: when the
  bar shows no open session, the PC counts as free. Switched on per cafe from the Spark Console; everywhere else, and
  wherever the bar cannot be read, Spark behaves exactly as in 0.4.21.
- **More detail in the cafe log.** The cafe software's version and what changes on the screen are now recorded, so
  questions from the field can be answered from telemetry.

## 0.4.21 (2 December 2026)

### Cafes

- **EveryCafe.** Cafes running EveryCafe (Ülkem Net) are recognised by venue setup with no consent screen and no hook
  lines. Spark reads EveryCafe's own session log: it stops about 2 seconds after a customer's session opens (or staff
  sign in at the PC); 5 seconds after the session closes the PC shows as free, and Spark starts working once it has
  stayed closed for 20 seconds. If EveryCafe is not running, Spark stays off.
  Other cafe software works exactly as before.
- **PanCafe lock screen.** A PC at PanCafe's lock screen shows as free after 5 seconds, and Spark starts working once
  it has stayed locked for 20 seconds, so a customer back within that time finds nothing started.
- **No new-nodes question.** Setting up an image that has never had Spark no longer stops to ask about new nodes; it
  goes straight on. Scripts that pass `--confirm-new-nodes` keep working (the switch is now ignored).

### Home PCs

- **Choose the drive for Spark's Linux disk.** Spark's Linux environment and the apps it runs live in one large file.
  If your PC has more than one fixed, internal drive, setup now asks which one it goes on, shows each drive's free
  space and names the roomiest. C: stays selected unless you pick another. The choice is made once at install; a PC
  that already has Spark keeps its disk on C:.
- **A softer free-space check.** Setup now stops only under 15 GB free on the chosen drive; from 15 to 40 GB it warns
  and you can continue anyway. Only the chosen drive counts.
- **A full drive pauses new work.** When the drive with Spark's Linux disk falls under 8 GB free, Spark takes no new
  work, and starts again by itself over 12 GB. This also applies to every home PC whose disk stays on C:. The service
  updates before the app; an app not yet updated shows this as "Paused: the system drive is nearly full" when the disk
  is on the system drive.

## 0.4.20

Everything since 0.4.18. (0.4.19 was a test build at one cafe and was never published.) Installed PCs update by
themselves; a cafe image gets it at its next image update (steps 3 and 4 of the [guide](README.md)).

### Cafes

- **A lost graphics card is handled, not guessed at.** When the NVIDIA driver on Windows says "GPU is lost"
  (nvidia-smi), or the card is lost on the Linux side, Spark stops offering the PC to Kinesis and restarts its own
  Linux once. On a cafe PC, Windows can also be restarted for it, but only when nobody is at the PC (no customer
  session, Windows locked or nobody signed in, no recent keyboard or mouse), after a 30-second warning that any key
  or mouse movement cancels, and only where Kinesis switches it on; it is off everywhere for now.
  Spark offers the PC again by itself once the card is back.
- **The GPU freeze watch is gone.** It judged freezes from power readings and could call a finished job a freeze. Spark
  now only records what the card reports, so the false "GPU frozen" and "GPU recovered" warnings stop.
- **Original CCBoot and PanCafe Pro.** Supported since 0.4.17, now faster: Spark now notices PanCafe's lock screen as
  Windows shows or hides it, instead of at its next 2-second check.
- **The boot type is read right away.** With the original CCBoot, Spark now reads at once whether a PC started as a
  customer PC or in edit (Super Client) mode. When CCBoot's log says which, customer PCs start working straight
  after boot, without the 2.5-minute wait.
- **No surprise new PCs in your account.** Setting up an image that has never had Spark makes every PC of the cafe a
  new node, so Spark now asks first: **Continue: make every PC a new node**. An image that already has Spark keeps its
  PCs, as before.
- **Fewer warnings.** PanCafe's two optional lines are no longer reported as missing; a PC's status reaches Kinesis even when one field in it is unusual, instead of being refused whole.
- **CafePlus menu path.** The setup screen and guide now point to **Ayarlar** > **Client Ayarları** >
  **Açma Kapama Scripti**.
- **The game pause never applies at a cafe PC** (the cafe software already says when a customer is there).

### Home PCs

- **Dashboard tiles show real figures**: processor, memory and graphics card, each on one line, with the reason
  shown when a figure cannot be read.
- **Checks before the administrator prompt.** Setup checks the PC first (graphics card, processor, memory, free disk space, virtualization) and
  says what Spark sends to Kinesis before you agree. An older processor (no AVX2) gets a note, not a refusal.
- **Windows 10: apps stay off your home network.** Kinesis work on Windows 10 runs only while that guard is
  confirmed in place.
- **Sleep and shutdown.** Spark pauses its work before the PC sleeps or shuts down.
- **Pause while you game (optional, off by default).** Spark can pause while another program uses the graphics card.
- **A required update never pops up over a game.**

### Everyone

- **The app is called Spark everywhere**: Installed apps, shortcuts, the Start menu, the tray (startup entry
  **Spark Notification Area**) and the setup window.
- **Signed code.** The files Spark installs are signed by Kinesis Network Inc., so Windows' Smart App Control lets
  them run. Windows may still say "Windows protected your PC" for a new release: click **More info**, check the
  publisher, then **Run anyway**.
