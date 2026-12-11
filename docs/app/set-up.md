# Set Up This Computer

Starfish Site opens its setup wizard at its first start. In five pages the wizard connects this computer to the main device, takes the folder with your cases and checks the computer. **Next** goes on to the following page, **Back** returns to the one before, and **Cancel** stops the setup.

## 1. Welcome

![The first page of the setup wizard, Welcome to the Starfish Site Setup Wizard](../assets/app/wizard-1-welcome.png){ width="580" }

The first page names the two things to have ready, the invitation file from the admin and the folder with this computer's cases. Click **Next**.

## 2. Open your invitation

![The page Open your invitation with an invitation file opened and a name typed in](../assets/app/wizard-2-invitation.png){ width="580" }

1. Keep **I have an invitation file** chosen and click **Browse...**.
2. Open the invitation file from the admin. The box **Invitation** shows the testbed, the address of the main device, the date until which the invitation works, and a note from the admin.
3. Type a name in **Name this computer**. The admin and the other sites see this name, and a name that says where the computer stands helps them, such as Hospital A, Room 3.
4. Click **Next**. Starfish connects to the main device, and the next page opens when it is done.

The admin may give you the address of the main device and a code in place of a file. In that case choose **I have the address and the code from the admin** and type both.

A computer that was set up before shows the box **Keep the connection this computer has**, ticked. Keep it ticked to stay connected as before, or open a new invitation to connect again.

## 3. Choose the folder with your cases

![The page Choose the folder with your cases, with 20 cases found](../assets/app/wizard-3-cases.png){ width="580" }

1. Click **Browse...** and choose the folder with your cases.
2. The box **What Starfish found** counts the cases. It says how many are ready for training and how many are kept for checking the model. Cases that Starfish cannot use are listed as left out, with the reason.
3. Click **Next**.

Starfish only reads the cases in this folder. It never changes, moves or sends them, and only what the model learns from them goes to the main device. New cases saved in this folder take part from the next round.

A folder with no usable case brings up the question **Do you want to keep this folder anyway?** Click **No** and choose the folder the admin named.

## 4. Check this computer

![The page Check this computer after a check where every line is green](../assets/app/wizard-4-check.png){ width="580" }

The check starts by itself. Starfish asks the main device one test question and trains a small model on made-up data, which can take a minute. The results appear under five headings, Settings, Main device, Cases, Processor and graphics card, and Practice training. A green tick marks a line that is fine, a yellow sign something to know, and a red mark a problem. The lines under Settings name technical settings that the admin may ask about.

The line under the list sums up the check.

| Line | What to do |
| --- | --- |
| All set. This computer can take part. | Click **Next** |
| This computer can take part. Look at the yellow lines for things to know. | Click **Next**, and tell the admin what the yellow lines say |
| The check found a problem. Each red line says what is wrong and what to do about it. | Read the red line and the text under it, and look it up in [When Something Seems Wrong](something-wrong.md#the-check). **Check Again** runs the check once more |

**Next** after a check with problems asks **Do you want to finish the setup anyway?** Click **No** to stay on the page and solve the problem first. **Yes** finishes the setup, and the main window can run the check again later.

## 5. Completing the Starfish Site Setup Wizard

![The last page of the setup wizard with both boxes ticked](../assets/app/wizard-5-finish.png){ width="580" }

The last page has two boxes, both ticked.

| Box | What it does |
| --- | --- |
| Start Starfish now | Starts Starfish when you click **Finish** |
| Start Starfish when I log on to this computer | Starts Starfish in the background every time you log on |

Keep both ticked and click **Finish**. The main window opens, as [The Main Window](main-window.md) describes, and the starfish icon appears in the notification area of the taskbar on Windows or in the menu bar on a Mac.

## Stopping the setup halfway

**Cancel** on the page of the folder or of the check asks **Do you want to quit the setup?** At that point this computer is connected to the main device already. Starfish Site opens the wizard again at its next start and goes on from there.

## Setting up again

**Set Up Again...** on the **Settings** tab of the main window opens the wizard again, for a new invitation or another folder of cases. A double-click on a new invitation file does the same, after the question **Do you want to set it up again with the invitation?**
