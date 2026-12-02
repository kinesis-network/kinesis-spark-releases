**English** | [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/CHANGES.tr.md)

# What's new in Spark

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
