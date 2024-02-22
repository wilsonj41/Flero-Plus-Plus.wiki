## Set up the dev container
1. Clone this git repository.
2. Switch to any branch you want by running `git checkout [branch-name-here]`.
3. Make sure that you have at least **Dev Containers** extension installed. The extension looks like the following:
    ![Dev Containers extension info](https://github.com/wilsonj41/Flero-Plus-Plus/blob/wiki/images/container_ext.png)
    If not, install it here: https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers

    (If you have installed **Remote Development** extension pack, the above extension has already been installed automatically for you.)
4. Open the project root directory in vscode.
5. There should be a popup near the bottom right corner of vscode that looks like the following:
![dev container popup](https://github.com/wilsonj41/Flero-Plus-Plus/blob/wiki/images/vscode_dev_container_popup.png)

   Click **Reopen in container**
- If this popup does not exist, please hold down `Ctrl+P` (on Windows) or `Command+P` (on Mac) and type

    > \> Dev Containers: Open Folder in Container...

    **IMPORTANT: the leading ">" is needed!**

    and then click on **Dev Containers: Open Folder in Container** and then select the project root directory on your computer.

6. Wait for vscode to do essential configurations.
7. Enjoy coding!

## Compile and Run Fleropp
1. Make sure that you are in the container
2. Build and/or run Fleropp:
    - To build Fleropp without running, select `Terminal > Run Task > Build Fleropp...` from vscode menu.
    - To build and run Fleropp, select `Terminal > Run Build Task` from vscode menu.
    - To run Fleropp without building, select `Terminal > Run Task > Run Fleropp...` from vscode menu.
3. Go to [http://localhost:8080](http://localhost:8080) in your browser to see this project in action.