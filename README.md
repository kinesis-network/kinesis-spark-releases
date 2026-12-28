**English** | [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/README.tr.md)

# Earn with your internet cafe's PCs

Kinesis rents out the graphics cards of your cafe PCs to people who need computing power, but only while no customer is using them. You earn for those hours. The moment a customer sits down, it stops and the PC is all theirs. The program that does this on each PC is called **Spark**.

Curious what your PCs could earn? Try the [GPU earnings calculator](https://kinesis.network/grid/join/gpu-calculator).

This guide sets it up for your whole cafe: first on the server, then on one PC. You do it one time. After that, Spark updates itself through the server.

* Spark is already in your cafe? Read [Cafes that already have Spark](#cafes-that-already-have-spark) first.
* No server, or just one PC? See [A PC with its own Windows](#a-pc-with-its-own-windows).

## Before you start

* **A diskless system.** Your PCs start from a server with one shared Windows image (such as CCBoot), and open their games from a disk on that server. This guide calls it the **game disk**.
* **The server.** You can sign in to its Windows as an administrator, and it has internet. Its game disk needs at least 15 GB free, and its C: drive at least 1 GB.
* **The image.** You can start one PC in super mode, save the image and send it to the PCs. The image needs Windows 11, version 22H2 or newer, with its updates installed.
* **The PCs.** Virtualization (SVM on AMD, VT-x on Intel) is on in the BIOS of every PC.
* **The graphics driver.** If your diskless system does not give the PCs their graphics driver by itself (for example the original CCBoot), the image must already carry a working NVIDIA driver. A PC whose graphics card that driver does not cover works without its GPU.
* **Your cafe software.** See the [list below](#supported-cafe-software).

**Super mode** is the mode in which you change the image and save it. CCBoot calls it **Super Client**.

Spark's own screens are in English and Turkish: press **EN** or **TR** at the top right.

## Step by step

### On the server

1. **Get your Kinesis account ready.** Open the invite link we sent you, then sign up or sign in with the cafe's own email. No invite? Write to **support@kinesis.network**. This website, [portal.kinesis.network](https://portal.kinesis.network), is where your PCs and earnings show. In the menu, click **Provide**, read the terms, tick the box and click **Agree & start providing**.
2. **Set up your cafe software.** Follow the page for your software in the [list below](#supported-cafe-software). With CafePlus you add two lines on the cashier PC, so it tells Spark when a customer starts and leaves. With PanCafe and EveryCafe there is nothing to add.
3. **Install Spark on the server.** On the server, open **https://portal.kinesis.network/spark-latest-installer**. It downloads the newest installer. Run it, accept the licence, click **Install** and say yes when Windows asks for approval. If Windows says "Windows protected your PC", click **More info**, check that the publisher is Kinesis Network Inc., then click **Run anyway**.
   You should see: Spark opens by itself and asks **Where are you installing Spark?** (If it does not open, click **Launch** in the installer.)
4. **Choose Café server and connect your account.** Click **Continue** on the large option **Café server**. If another option is the large one, click **Café server** first. Spark now shows a QR code: scan it with your phone. No phone at hand? Click the address on the screen: it opens on the server with the code filled in. Sign in, check that the page and Spark show the same code, and click **Connect**.
   You should see: Spark goes on by itself.
   <details><summary>The account belongs to someone who isn't here?</summary>

   Click the copy button next to the address (**Copy link**) and send them the link. They can approve it from anywhere. You can close Spark in the meantime: when you open it again, it goes on from this step.

   Connect the cafe's **own** account, not the account of someone helping you: every PC joins the account you connect here, and that account gets the earnings.
   </details>
   <details><summary>Can't connect this way?</summary>

   Use a token instead. On any computer, sign in to your Kinesis account and go to **Provide** > **Fleet** > **Add machines** > **Windows**. Click the small link **Already installed? Get a provision token**, then **Token for a diskless venue**, then **Continue**, then **Create venue token**, and copy the token. In Spark, click **Use a token instead**, paste it, tick the confirmation box and click **Continue with this token**. New PCs can join with it for one year.

   Never press **Revoke** next to a code whose image is still in use: PCs that have not joined yet could no longer join.
   </details>
5. **Choose the game disk.** Spark asks **Which disk do your café PCs open their games from?** Pick that disk and click **Continue**. Remember it: you will pick the same one on the café PC. If Windows asks for approval again, say yes. Then wait until every line has a tick. The first download is large, so this can take a while. It goes on by itself, also when you close the window.
   You should see: **Everything is set up. You can close this window.**

### On one PC

6. **Run Spark Setup in super mode.** Start one cafe PC in super mode. Open the game disk and run **Kinesis\Spark Setup**. (Can't see the file? Use the same download link as in step 3.) In Spark, click **Continue** on **Café PC in super mode**. This part can take several minutes. If Spark says **Windows needs a restart**, click **Restart now** and start the PC in super mode again: Spark opens by itself and goes on.
   Then Spark shows the disks. The one you set up from the server is already on top: click **Continue**. There is no account to connect here, it comes from the server.
7. **Save the image.** Do not save while Spark says **Don't save the image yet**. When the green box **Save the image** appears, do what it says: click **Shut down this PC**, save the image in your diskless system and turn super mode off. Keep the previous image until your PCs run well.
8. **Start one PC and check it.** Start one cafe PC as usual. Within a few minutes it appears in your Kinesis account under **Provide** > **Fleet**, on the **Spark Status** tab. Open a customer session on it from the cashier PC: Spark stops within about 20 seconds. Lock it again: Spark goes back to work within about a minute. If all of that is right, restart the rest of the PCs.

Done. The setup file on the game disk removes itself when it is no longer needed.

## Cafes that already have Spark

**Never uninstall the old Spark first.** Run the new installer over it. Your PCs then keep their places in your account.

1. Do steps 3 to 5 on the server. Connect the **same account** your PCs are in now.
2. Do steps 6 to 8 on one PC in super mode. Spark says that it is already in this image and that every PC keeps its node (its place in your account). Click **Continue**. Spark also removes old files that earlier versions left in the image.

With CafePlus, the two lines on the cashier PC stay as they are.

## A PC with its own Windows

For a PC that does not start from a server, run the [same installer](https://portal.kinesis.network/spark-latest-installer) on that PC. Choose **Normal PC**, click **Continue** and follow the screens. You connect it with your phone in the same way. If you have several of these PCs, do this on each one.

## Supported cafe software

<!-- Maintainers: to support new cafe software, add one row here (and the same row in README.tr.md),
     plus hooks/<software>.md and hooks/<software>.tr.md written like hooks/cafeplus.md.
     Nothing else in this README needs to change. -->

| Cafe software | Setup page |
|---|---|
| AKINSOFT CafePlus | [English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/cafeplus.md) · [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/cafeplus.tr.md) |
| PanCafe Pro | [English](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/pancafe.md) · [Türkçe](https://github.com/kinesis-network/kinesis-spark-releases/blob/main/hooks/pancafe.tr.md) |
| EveryCafe | Nothing to set up |

Using different cafe software? Spark then can't see your customers' sessions by itself. If your software can run a command when a session opens and when the PC locks, add the lines Spark shows on its last screen. **Without them, Spark keeps working while customers use the PCs.** Email **support@kinesis.network** and we'll help.

## Day to day

* **Spark updates come through the server.** The server downloads each new version, tries it itself and puts it on the game disk. Your PCs take it at their next restart. You do not have to edit the image. Keep the server on and connected to the internet.
* **The Linux part comes from the game disk too.** Spark does its work in a small Linux system of its own. Your PCs now start it from the game disk, so its updates also arrive through the server and you do not save the image again for them. If a PC can't use the game disk, Spark says why and starts by itself as soon as it can.
* **To see how the server is doing**, open Spark on it. It says **Everything is up to date** or what is not, and shows the version, the disk and the account. **Change disk** and **Change account** are there too.
* **A second Windows image?** Do steps 6 to 8 with that image. In step 6, use the download link instead of the file (it is in Spark on the server, and in step 3): Spark removes the file from the game disk once the first image is done.
* **Game and Windows updates** in super mode need nothing from Spark. While you edit the image, Spark does not work and does not add a PC to your account.
* **After you put a new NVIDIA driver in the image**, and before you save it: press Windows+R, paste the line below, press Enter, click **Continue** and wait for **Save the image**. Do this before every save if Spark told you that it does not recognise your diskless system.

  ```
  cmd /v /c "cd /d C:\Program Files&path Kinesis Spark;Dynamo;!PATH!&start Dynamo.Spark.Ui.exe --open"
  ```
* **Never add Spark to your cafe software's banned-program or "programs to terminate" list**: the cafe software would stop Spark on every PC.

## If something goes wrong

<details><summary>Spark says "Super mode is off"</summary>

Nothing would be saved this way. Start the PC in super mode, then open Spark Setup again.
</details>

<details><summary>The café PC does not show the disk from the server</summary>

Check that the game disk is connected in super mode, then click **Look again**. If you pick a different disk than on the server, Spark won't start on your PCs.
</details>

<details><summary>You set up the café PC before the server</summary>

With an image that never had Spark, that is fine. Spark then asks you to connect your account on that PC, as in step 4. Save the image when Spark says so. Then set up the server with the same account and the same disk, and restart the PCs. If the image already had Spark, set up the server first, then do steps 6 to 8.
</details>

<details><summary>A PC does not show up in your account</summary>

On that PC, open Start, type `cmd`, right-click **Command Prompt** and choose **Run as administrator**. Run these three lines:

```
cd /d "C:\Program Files" & path Kinesis Spark;Dynamo;%PATH%
Dynamo.Spark.WinService.exe status
Dynamo.Spark.WinService.exe venue doctor
```

Send what they show, and the PC's name, to **support@kinesis.network**.
</details>
