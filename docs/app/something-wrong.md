# When Something Seems Wrong

Most problems come from the network or from an invitation that was used or has expired, and the admin of the main device can solve both. This page lists the messages of Starfish Site, what each means and what to do. In the check's own lines, the router is the main device.

## First steps

1. Click **Check This Computer...** on the **Status** tab. Each red line says what is wrong and what to do about it.
2. Look at the **Activity** tab for lines that start with **Error.**
3. Click **Contact the Admin...** on the **Status** tab for the admin's note on how to reach them, and tell the admin what the window says.

## During the setup

| Message | What to do |
| --- | --- |
| This file is not an invitation from Starfish. | Choose the file whose name ends in `.starfish-invitation` |
| This invitation expired on ... Ask the admin for a new one. | Ask the admin for a new invitation |
| The main device refused the invitation. It may have been used already or have expired. | Each invitation works once. Ask the admin for a new one |
| This computer cannot reach the main device. | Check that the computer is connected to the network, by cable or wifi, and ask the admin whether the main device is running |
| The main device's security certificate is not trusted by this computer. | Use the invitation file from the admin. It carries the certificate this computer needs |
| The address of the main device is not complete. | Check the address the admin gave you, or use the invitation file |
| The main device could not set up this computer. If another site already uses this name, try another one. | Type another name in **Name this computer**. If the message comes back, tell the admin the details it shows |
| No usable case was found in this folder. | Click **No** and choose the folder the admin named |

## The check

![A check whose line about the main device is red](../assets/app/wizard-4-check-problem.png){ width="580" }

| Red line | What to do |
| --- | --- |
| The router cannot be reached | Check the network cable or wifi. If other websites open, ask the admin whether the main device is running and whether this network can reach it |
| The router's HTTPS certificate is not trusted | Click **Set Up Again...** on the **Settings** tab and open the invitation file from the admin |
| The router refused this site's credentials | The main device no longer accepts this computer. Ask the admin for a new invitation and use it through **Set Up Again...** |
| The router does not know site ... | Ask the admin for a new invitation and use it through **Set Up Again...** |
| ... holds no usable sample | The folder holds no case Starfish can use. Choose the folder the admin named with **Change Cases Folder** |
| The check stopped with an error | Tell the admin the lines under it |

The lines under Settings and Processor and graphics card name technical settings. A red line there goes to the admin as it stands.

## In the main window

![The Status tab while the main device cannot be reached](../assets/app/main-status-unreachable.png){ width="640" }

| What the window says | What to do |
| --- | --- |
| The main device cannot be reached, in **Connection** | Starfish keeps trying by itself. Check the network, and tell the admin if it lasts longer than a few minutes |
| The main device cannot be reached. Starfish keeps trying., in **Activity** | The same. The line **The main device can be reached again.** follows once the connection is back |
| The main device's certificate is not trusted | Click **Set Up Again...** on the **Settings** tab and open the invitation file from the admin |
| The main device refused this computer's key | Ask the admin for a new invitation and use it through **Set Up Again...** |
| The main device does not know this computer | Ask the admin for a new invitation and use it through **Set Up Again...** |
| This computer is not set up | Click **Set Up Again...** on the **Settings** tab |
| Starfish could not start on this computer. | Tell the admin the details the message shows |
| Stopping after an error, or Stopped by an error | Tell the admin. The **Activity** tab shows the error |
| Starfish is stopped | Click **Start**, unless the admin asked you to stop |

## The starfish icon is gone

Exit closes the starfish icon, and a restart of the computer closes it as well when Starfish does not start at log on. Open Starfish Site from the Start menu on Windows or from **Applications** on a Mac. The main window opens, and **Start** starts Starfish if it does not run.

On Windows the icon may also sit behind the small arrow of the notification area.

## What to send the admin

The admin may ask for the logs of this computer. **Open Log Folder** in the menu **File** opens the folder that holds them. On Windows it is `C:\Users\<your name>\.starfish-site\logs`, and on a Mac `.starfish-site/logs` in your home folder. The files `starfish-site.log` and `starfish-site-stderr.log` are the ones the admin needs. They hold what Starfish did and no case files.
