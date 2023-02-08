1. Download/clone the repo
2. Open a Chromium-based browser (Chrome, Edge, Brave, Opera, Etc.)
3. Navigate to the extensions management tool (for google chrome it's at `chrome://extensions`, for microsoft edge its at `edge://extensions`)
4. Turn on Developer Mode, which will look like a switch somewhere in the webpage
5. Click Load Unpacked and navigate to the `/src/` folder in this repository
6. The extension should now be installed. Click the reload button on the extension to reload any code changes.
7. (Necessary for dev builds) If the keybind doesn't seem to be working, you'll most likely need to navigate to the shortcuts page and manually set it. Usually, you'll need to add `/shortcuts` to the end of the extension management url, so for Chrome, it would be `chrome://extensions/shortcuts`, for Edge it would be `edge://extensions/shortcuts`, etc. From there, you can see the SmarterTabSwitching extension and set the keybind.