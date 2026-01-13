> [!IMPORTANT]
> Mable is in open-beta. You may experience bugs and software instability.
>

# Install on Windows

### Step 1: Download the installer

- Go to [releases and download](https://github.com/n-xiao/mable/releases) the `zip` file containing the latest version of Mable.
- Open the `zip` file with File Explorer and click `Extract All`.

### Step 2: Disable Smart App Control
> [!WARNING]
> The installer will **malfunction** if Smart App Control is enabled.\
> [Why does this happen?](https://github.com/n-xiao/mable/wiki/Notarising-Problem)
>

You only have to do this once.
- Open the `Windows Security` app
- Navigate to the `App & browser control` section
- Under `Smart App Control`, click `Smart App Control settings`
- Ensure that `Smart App Control` is **turned off**.

<img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/win/windows-sac.png" width="500"/>
<br/><br/>

If you accidentally ran the installer with Smart App Control enabled,
- Open `Task Manager` by pressing `ctrl+shift+escape` simultaneously.
- Locate the process named `Installer of mable` and click `End task`.
- You can then restart Step 2 and continue as usual.

### Step 3: Run the installer

- You can now double click the installer and follow the instructions provided.
- Once the installer has finished running, you can launch Mable.
  - Mable will store its data in `C:\Users\your-name\mable_data`.

# Install on MacOS

> [!NOTE]
> Intel Macs are not supported at the moment.\
> If you have an Intel Mac, you can still build Mable from source.
>

### Step 1: Download the app

- Go to [releases and download](https://github.com/n-xiao/mable/releases) the `zip` file containing the latest version of Mable.
- Extract the `zip` file by double clicking it.
- Move Mable to your `Applications` folder (Recommended).

<img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/mac/applications-folder-mac.png"
width=600/>

### Step 2: Launch the app

- Attempt to launch Mable.

> [!NOTE]
> Mable may not start. **This is normal** — just click **Done**.\
> <img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/mac/not-opened-mac.png"
width=300/>\
> [Why does this happen?](https://github.com/n-xiao/mable/wiki/Notarising-Problem)
>

Continue with the steps below; you only have to do this once:
- Open `System Settings` and navigate to `Privacy & Security`.
- In `Privacy & Security`, scroll all the way down.
- Under the `Security` subsection, you should see that "mable was blocked..."
- Click **Open Anyway**

<img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/mac/settings-mac.png"
width=500/>

- Click **Open Anyway** again for the popup that is shown.

<img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/mac/open-anyway-mac.png"
width=300/>

- Authorise the action with Touch ID or your Password.

<img src="https://github.com/n-xiao/mable-artifacts/blob/main/media/user-docs/install-problems-pictures/mac/verify-open-mac.png"
width=300/>

Mable should now launch properly. **You do not need to repeat the steps above when you launch the app again.**

If you reinstall/update Mable, you may have to repeat the steps above.

Mable will store its data in `/Users/your-name/mable_data`.
