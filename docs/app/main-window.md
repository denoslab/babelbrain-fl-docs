# The Main Window

The main window shows what Starfish does on this computer. Its five tabs are **Status**, **Projects**, **Cases**, **Activity** and **Settings**. The bar at the bottom of the window always shows the connection to the main device, this computer's name and whether Starfish is running.

During a run there is nothing to do in this window. The admin of the main device starts and stops the rounds, and Starfish trains by itself while you keep using the computer as usual.

## Status

![The Status tab while this computer trains in round 2 of 3](../assets/app/main-status-training.png){ width="640" }

The group **Starfish on this computer** says in its large line what Starfish does at the moment, and the line under it adds the project. During a round a bar shows the round out of all rounds of the run. The buttons **Start** and **Stop** sit at its right.

| Large line | Meaning |
| --- | --- |
| Starfish is running | Starfish waits for the admin to start a round. Nothing needs your action |
| Waiting for the round to start | A round is about to begin |
| Getting the cases ready | Starfish reads the cases of this computer |
| Training on this computer | Starfish trains the model on the cases of this computer |
| Sending what this computer learned | Starfish sends the change to the model to the main device. The cases stay on this computer |
| Waiting for the other sites | This computer is done with the round and waits for the other computers |
| Combining what the sites learned | The coordinator combines the changes of all computers into one model |
| Finished | The run is over |
| Sitting out this round | This computer takes no part in this round |
| Starfish is stopping | Starfish stops when the step in progress ends |
| Starfish is stopped | This computer takes no part in training until you click **Start** |
| Stopping after an error, Stopped by an error | See [When Something Seems Wrong](something-wrong.md#in-the-main-window) |

![The Status tab while Starfish waits for the admin to start a round](../assets/app/main-status-waiting.png){ width="640" }

The group **Main device** shows the address of the main device, the connection and the name of this computer. **Connected** means that everything works. Any other text says what is wrong, as [When Something Seems Wrong](something-wrong.md#in-the-main-window) lists.

The group **If something seems wrong** holds three buttons.

| Button | What it does |
| --- | --- |
| Check This Computer... | Runs the same check as during the setup and says what to do about any problem |
| Show Activity | Opens the **Activity** tab, with the time of each step |
| Contact the Admin... | Shows the note from the admin, such as how to reach them |

## Start and stop

**Start** starts Starfish, and **Stop** lets the step in progress finish and then stops it. The menu **Site** also holds **Stop Now**, which stops Starfish at once. The round on this computer then starts over when Starfish runs again.

The other computers of a run wait for this one in every round. During a run, stop Starfish only when the admin agrees, and keep the computer on, plugged in and awake. A computer that sleeps or shuts down in the middle of a round holds up that round for every site. After a restart Starfish starts again by itself at log on, as long as **Start Starfish when I log on to this computer** is ticked on the **Settings** tab.

![The Status tab while Starfish is stopped, with the Start button ready](../assets/app/main-status-stopped.png){ width="640" }

## Projects

![The Projects tab with two projects](../assets/app/main-projects.png){ width="640" }

**Projects** lists the projects this computer takes part in, with its role, the round and the state of each. The role is **Participant** for most computers, and **Coordinator** for the one computer that combines the changes and tests each new model. The admin starts and stops the projects, and nothing on this tab needs your action.

## Cases

![The Cases tab with 20 cases found](../assets/app/main-cases.png){ width="640" }

**Cases** shows the folder with this computer's cases and what Starfish found in it. **Look Again** counts the cases once more after new ones were saved, and **Open Folder** opens the folder. **Change Folder...** chooses another folder, which Starfish uses from its next start. A running Starfish then says so, and **Stop** followed by **Start** puts the new folder to use at once.

## Activity

![The Activity tab with the steps of round 1 and round 2](../assets/app/main-activity.png){ width="640" }

**Activity** lists what Starfish did, newest first, with the date and time of each step. **Show all details** adds the technical lines that the admin may ask about, and **Open Log File** opens the full log.

## Settings

![The Settings tab](../assets/app/main-settings.png){ width="640" }

| Group | Setting |
| --- | --- |
| Starting | **Start Starfish when I log on to this computer** starts Starfish in the background each time you log on |
| Training | **Train on** chooses the processor or the graphics card. Keep **Automatic choice** unless the admin asks for another. A change applies from the next start of Starfish |
| This computer | **Site folder** holds the settings and logs of Starfish, and **Site ID** names this computer for the admin. **Set Up Again...** opens the setup wizard for a new invitation or another folder of cases |

## The starfish icon

The close button of the window hides the window, and Starfish keeps working. The starfish icon stays in the notification area of the taskbar on Windows, at the bottom right of the screen, and in the menu bar at the top of the screen on a Mac. On Windows the icon may sit behind the small arrow of the notification area. A click on the icon opens the window again, and its menu holds **Open Starfish Site**, **Start**, **Stop** and **Exit**.

## Exit

**Exit** in the menu **File** or in the menu of the starfish icon closes the window and the icon. While Starfish runs, Exit asks **Do you want to stop Starfish as well?**

| Answer | What happens |
| --- | --- |
| Yes | Starfish stops, and the window and the icon close |
| No | Starfish keeps working without the window and the icon |
| Cancel | Nothing changes |

Starfish Site opens again from the Start menu on Windows or from **Applications** on a Mac.

## Menus and help

The toolbar under the menus repeats the most used commands, **Start**, **Stop**, **Check This Computer**, **Change Cases Folder**, **Refresh** and **Starfish Site Help**. **Refresh** asks the main device for the latest state at once, which the window otherwise does every 10 seconds. **Starfish Site Help** opens these pages, and **About Starfish Site** in the menu **Help** shows the version.
