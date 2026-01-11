# Install on Windows

### Step 1: Download the installer

- Go to [releases](https://github.com/n-xiao/mable/releases) and download the `zip` file containing the latest version of Mable.
- Open the `zip` file with File Explorer and click `Extract All`.

### Step 2: Disable Smart App Control
> [!WARNING]
> The installer will **malfunction** if Smart App Control is enabled.
>

You only have to do this once.
- Open the `Windows Security` app
- Navigate to the `App & browser control` section
- Under `Smart App Control`, click `Smart App Control settings`
- Ensure that `Smart App Control` is **turned off**.

If you accidentally ran the installer with Smart App Control enabled,
- Open `Task Manager` by pressing `ctrl+shift+escape` simultaneously.
- Locate the process named `Installer of mable` and click `End task`.
- You can then follow the steps above and continue as normal.

### Step 3: Run the installer

- You can now double click the installer and follow the instructions provided.
- Once the installer has finished running, you can launch Mable.
  - Mable will store its data in `C:\Users\your-name\mable_data`.

# Install on MacOS

### Step 1: Download the app

- Go to [releases](https://github.com/n-xiao/mable/releases) and download the `zip` file containing the latest version of Mable.
- Extract the `zip` file with Finder.
- Move Mable to your `Applications` folder (Recommended).

### Step 2: Launch the app

- Attempt to launch Mable.

> [!NOTE]
> Mable may not start. **This is normal.**
>

Continue with the steps below — you only have to do this once:
- Open `System Settings` and navigate to `Privacy & Security`.
- In `Privacy & Security`, scroll all the way down.
- Under the `Security` subsection, you should see that "mable was blocked..."
- Click **Open Anyway**, and click **Open Anyway** again for the popup that is shown.
- Authorise the action with Touch ID or your Password.

Mable should now launch properly. You do not need to repeat the steps above when you launch the app again.

If you reinstall/update Mable, you may have to repeat the steps above.
