# Zen Browser setup on Linux

Use this checklist to restore Space icons, URL routing, and keyboard shortcuts
on a fresh Zen profile. TeamCity, ChatGPT, and Confluence are Spaces inside one
profile.

## Install the files

Keep the tracked stylesheet and SVGs in the top-level `chrome/` directory
under `~/.config/zen`:

```text
~/.config/zen/
└── chrome/
    ├── userChrome.css
    └── icons/
        ├── teamcity.svg
        ├── chatgpt.svg
        └── confluence.svg
```

### Link the files into a profile

1. Open `about:profiles` in your usual Zen window. Copy the **Root Directory**
   of the profile marked **in use**. Use that path for `zen_profile` below.
2. If the profile already has a real `chrome/icons/` directory or
   `chrome/userChrome.css` file, compare it with the tracked copy. Once you
   have copied over any edits you want to keep, rename the old profile
   entries to unused backup names such as `icons.bak` and
   `userChrome.css.bak`. Keep any `chrome/zen-themes.css` in place. Zen Mods
   regenerates it.
3. Create the links from the profile back to the tracked files. The example
   uses the current profile's path. Substitute your own on a fresh install.

   ```bash
   zen_config="$HOME/.config/zen"
   zen_profile="$zen_config/9gs8czuy.My custom profile"

   mkdir -p -- "$zen_profile/chrome"
   ln -sT -- "$zen_config/chrome/icons" "$zen_profile/chrome/icons"
   ln -sT -- "$zen_config/chrome/userChrome.css" "$zen_profile/chrome/userChrome.css"
   ls -l -- "$zen_profile/chrome/icons" "$zen_profile/chrome/userChrome.css"
   ```

   The quoted paths handle spaces in the profile directory name. On Linux,
   `ln -sT` fails if the destination already exists, including when
   `chrome/icons` is an existing directory. Keep the profile links local and
   commit the real files under the top-level `chrome/` directory.

### Enable the stylesheet

In `about:config`, set
`toolkit.legacyUserProfileCustomizations.stylesheets` to `true`.
To version-control this preference, add the following to a tracked
`user.js` and deploy it at the profile root. Merge the preference into any
existing `user.js`. Zen reads it at startup.

```js
user_pref("toolkit.legacyUserProfileCustomizations.stylesheets", true);
```

Fully quit and reopen Zen after installing the links. If you already set up
the Space IDs, check that all three logos appear. For a fresh profile, set up
the IDs below first.

## Create the Spaces and find their IDs

1. Create or locate **TeamCity**, **ChatGPT**, and **Confluence**. Give each a
   built-in emoji using Zen's Space icon picker so the header reserves an icon
   slot for the CSS override.
2. Open the regular Developer Tools with **F12**, then press **F1** to open
   their settings. Under **Advanced Settings**, enable **Enable browser chrome
   and add-on debugging toolboxes** and **Enable remote debugging**.
3. In the main Zen window, press **Ctrl+Alt+Shift+I**, or use
   **Developer → Browser Toolbox**. Accept the connection prompt if shown.
   Select **Inspector** in the separate Browser Toolbox window, which can
   inspect the browser UI.
4. If the sidebar auto-hides, focus the main Zen window and press
   **Ctrl+Alt+S** to keep the floating sidebar visible. You can also right-click
   empty toolbar space and turn off **Compact Mode → Enable compact mode**.
5. Use the Browser Toolbox's element picker on each Space button. Find the
   enclosing `toolbarbutton` and copy its `zen-workspace-id` value exactly,
   including the braces. This setup used
   `{834c62bd-4f20-49f9-be21-ad2cd49bd1cb}` for ChatGPT. Recheck IDs if the
   Spaces were recreated or you moved to a new profile.
6. Update all references to each Space ID in `userChrome.css`. The switcher
   uses `toolbarbutton[zen-workspace-id="…"]`, and the header is inside
   `zen-workspace[id="…"]`. Use a relative URL such as
   `url("icons/chatgpt.svg")` in each mapping.
7. For the dark theme, keep
   `--custom-space-icon-filter: invert(1);` in the **ChatGPT mapping**.
   Keep `filter: var(--custom-space-icon-filter, none);` in the shared rule
   that draws the icons. The filter belongs on the icon elements so it affects
   the logo alone.
8. Fully quit and reopen Zen. Verify all three logos in the Space switcher and
   in the Space headers. If a selector stopped matching after a Zen update,
   inspect the affected element again to check its class and attributes.

## Route domains to specific Spaces

1. Open a page on the site you want to route, such as a TeamCity build page.
2. Right-click its tab and choose **Add Route for Domain**. Check the
   hostname Zen picked up, select the destination Space, and save the route.
   Use your actual TeamCity and Confluence hostnames. For ChatGPT, use
   `chatgpt.com`.
3. To review or edit routes, open **Library → Space Routing**. On older Zen
   versions, open the three-dot menu next to the Space name and choose
   **Space Routing Settings**.
4. Switch to another Space and open a link to the routed hostname in a new
   tab. Check that the tab lands in the destination Space. Repeat for each
   hostname you configured.

## Assign keyboard shortcuts to specific Spaces

1. Check the order of your Spaces in the sidebar and count from 1.
2. Open `about:keyboard` in Zen. On older versions, use
   **Settings → Keyboard Shortcuts**.
3. Find the **Switch to … Space** action for the position you want. For
   example, if TeamCity is your third Space, edit the shortcut for the third
   Space and press **Ctrl+Alt+3** if that combination is free in Regolith.
4. With the main Zen window focused, test the shortcut from a different
   Space. Repeat for ChatGPT and Confluence using their positions and your
   preferred keys.
5. Recheck these assignments after reordering your Spaces. The shortcuts
   target positions, so a different Space can take over a shortcut when its
   position changes.

Use **Ctrl+Alt+Q** and **Ctrl+Alt+E** to cycle to the previous or next Space
with the default Linux bindings used in this setup.

## What goes in Git

Track this README, `chrome/userChrome.css`, `chrome/icons/*.svg`, and any
curated `user.js`. Keep the live profile, generated `zen-themes.css`,
`profiles.ini`, and `installs.ini` local. The two INI files record the
profile directory and installation-specific defaults. Use `about:profiles`
to find the right destination on each machine.

## References

- [Zen release notes on Space Routing and keyboard settings](https://zen-browser.app/release-notes/1.23.2b/)
- [Zen Compact Mode](https://docs.zen-browser.app/user-manual/compact-mode)
- [Mozilla Browser Toolbox](https://source.firefox.dev/docs/devtools-user/browser_toolbox/)
