## Introduction
Countdowns (aka Tasks) are interactive "chits" which counts down the number of days you have left, until a deadline (which you would have specified). A *day* is considered over at the stroke of midnight, meaning the number of remaining days only decreases by one after the last second of any given day is over.

## Creating a Countdown
In Mable, you can create a Countdown by right-clicking anywhere in the Countdown view to open a menu. You can select **New Task...** to open the Countdown creator window.

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-creation-1.gif" height="400"/>
  <figcaption><sub><br></br>Creating a Countdown</sub></figcaption>
</figure>
</div>
<br></br>

You should specify the name of your Countdown, and its deadline. You can either specify the deadline by entering the exact date of the deadline, or you can specify the amount of days you currently have left *until* the deadline. Using either option will automatically update the other option.

Once you have filled in the required fields, you can click the **create** button to create the new Countdown. Your changes will be saved automatically.

> [!Tip]
> You can make as many duplicates, or copies, of any Countdown, as you want — there are no limits.
>

## Hovering over a Countdown
You can use your mouse cursor to hover over a Countdown, revealing additional information about the Countdown.

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdowns-demo.gif" height="200"/>
  <figcaption><sub><br></br>Hovering over a Countdown</sub></figcaption>
</figure>
</div>
<br></br>

On the left, just above the Countdown, the *ghost text* will provide the current status of the Countdown: it can be "Ongoing", "Completed", "Overdue", "Due tomorrow" or "Due today". In this example, the Countdown is marked as "Ongoing". On the right, it displays the Countdown's due date.

To cancel the creation of a Countdown, you can simply close the Countdown creator window.

> [!Important]
> As of version `2.0.0-beta`, dates are exclusively shown in the following format: `day/month/year`. Customisation options have been planned and/or are in the works.
>

## Selecting Countdowns
In Mable, you can use your mouse to left-click any individual Countdown you wish to select it. Selected Countdowns are highlighted, and their *ghost text* will remain visible.

### Selecting with shift-click
When you select a Countdown, you can **hold down** your `Shift` key and select **another** Countdown to select **all other Countdowns** that are in between, inclusively.

> [!Tip]
> - If you shift-click on any Countdown whilst no Countdown is selected, all Countdowns between the first Countdown and the Countdown that was clicked on will be selected, inclusively.
> - If you click, then shift-click on the same Countdown, that Countdown and all other Countdowns that follow it will be selected, until the last Countdown.
>

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-shift-select.gif" height="400"/>
  <figcaption><sub><br></br>Selecting multiple Countdowns with shift-click</sub></figcaption>
</figure>
</div>
<br></br>

You can click on any empty space to deselect all Countdowns.

<br></br>

### Selecting with meta-click
In Mable, if you hold down your *meta* key (`Ctrl` on Windows and `⌘ command` for Mac), you can select — or deselect — multiple, individual Countdowns.

> [!Tip]
> Meta-click and shift-click functionalities compliment each other; you can use shift-click to select multiple Countdowns, then meta-click to deselect certain Countdowns, as demonstrated below.
>

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-meta-select.gif" height="400"/>
  <figcaption><sub><br></br>Deselecting multiple Countdowns with shift-click</sub></figcaption>
</figure>
</div>
<br></br>

<br></br>

### Selecting with the dropdown menu
You can select/deselect all Countdowns by right-clicking anywhere in the Countdown view and using the dropdown menu option provided.

## Editing a Countdown
To edit a Countdown, hover over the Countdown you want to edit and right-click with your mouse. Click the **Edit...** option in the dropdown menu provided, which will launch the Countdown editing window. The existing details of the Countdown would be auto-filled for your convenience.

> [!Note]
> You can only edit one Countdown at a time.
>

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-edit.gif" height="400"/>
  <figcaption><sub><br></br>Editing a Countdown</sub></figcaption>
</figure>
</div>
<br></br>

Once you are satisfied with your changes, you can click on the **confirm edits** button and your changes will be saved.

If you do not wish to make any modifications, you can always close the window. Your changes **will not** be saved.

> [!Important]
> If you change the deadline for a Countdown, Mable will **automatically** reorder all Countdowns to ensure that the Countdown which is due soonest appears first (from the top left) of the Countdown view.
>
>

## Deleting a Countdown

> [!Caution]
> As of version `2.0.0-beta`, this action cannot be undone. Undo and redo options have been planned/are in the works.
>

To delete a Countdown, hover over the Countdown you wish to delete, right-click with your mouse and click **Delete**. 

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-delete.gif" height="400"/>
  <figcaption><sub><br></br>Deleting a Countdown</sub></figcaption>
</figure>
</div>
<br></br>

> [!Tip]
> You can delete multiple selected Countdowns at once.
>

## Marking a Countdown as complete
Instead of deleting a Countdown, you can always mark it as complete. Similar to how you would delete a Countdown, right-click on your desired Countdown and click **Mark as complete** in the dropdown menu. 

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-mark-complete.png" height="400"/>
  <figcaption><sub><br></br>Marking a Countdown as complete</sub></figcaption>
</figure>
</div>
<br></br>

> [!Tip]
> You can mark multiple selected Countdowns as complete, at once.
>

This action **removes** the selected Countdown(s) from all folders and **moves** them to the **All completed** folder.

## Appearances
Countdowns can have multiple appearances as they change **dynamically**, based on the amount of time which remains. In the image below, you can see how Countdowns that are overdue *(where their deadline has passed, but have not yet been marked as completed)*, due today *(due in 0 days)* or due tomorrow *(due in 1 day)*, are marked differently in comparison to a normal ongoing Countdown.

<div align="center">
<figure>
  <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/countdowns/mable-countdown-appearances.png" height="400"/>
  <figcaption><sub><br></br>Different appearances of Countdowns</sub></figcaption>
</figure>
</div>
<br></br>