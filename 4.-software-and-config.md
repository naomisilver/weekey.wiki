## 4.0 Control Software

- In the previous step, you should've downloaded the latest firmware and control software, if not, download it [here](https://github.com/naomisilver/weekey/releases)

- Once unpacked you should find an exe called `WeeKey Control`, you can move that directory anywhere you like, but when ready double click the exe to run it and you should see it in your hidden apps tray like so:

<p align=center>
<img width="256" height="110" alt="image" src="https://github.com/user-attachments/assets/86d90783-9c7c-4101-a335-c9338478fa6f" />
</p>

- Currently, it will not do anything but right clicking with reveal a sub menu that shows the following options:

<p align=center>
<img width="260" height="124" alt="image" src="https://github.com/user-attachments/assets/7a3fe45d-c790-4b14-8667-6968d6256510" />
</p>

- Those settings do the following:
1. Show notifications is mostly used for debugging but allows you to see what action is run when pressing a key or viewing error messages when something goes wrong
2. Open config will open the configuration yml file in your OS' default yml editor. For specifics on what you can do and how to do it, you can read the instructions within the yml file.
3. Exit will close the program. 

- If you think the control software is missing a preset you would like, open an issue in the [issue's tab](https://github.com/naomisilver/weekey/issues) with the `new action preset` label.

- Of course you're not just limited to what exists in the control program. You can place a `#` at the beginning of the line of say `F13` and assign it to mute or deafen in discord.