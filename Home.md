# turbomost

**turbomost is a terminal client for Mattermost.** It shows the channels of
several servers in one tree, with messages, threads, files and images, and
sends desktop notifications for new messages. It runs full screen in a
terminal and works like [mcommander](https://github.com/blue-panels/mcommander)
and [bluerig](https://github.com/blue-panels/bluerig), on whose widgets it is
built: F1 is help, F2 the menu, F10 quits.

![turbomost: two servers in one tree, a thread, search with a typo, the files of a channel and the notifications](https://raw.githubusercontent.com/wiki/blue-panels/turbomost/assets/overview.gif)

## What it does

| | |
|---|---|
| **[Signing in](Signing-in)** | A token from the browser, a password, or single sign-on; more servers added at any time. |
| **[Reading and writing](Reading-and-writing)** | The channel tree with unread counts and pinned channels, Markdown, reactions, completion of people, channels, emoji and commands, editing and deleting. |
| **[Threads and mentions](Threads-and-mentions)** | Threads beside the channel, the list of threads you follow, and Recent mentions on all servers. |
| **[Search](Search)** | Live search in the channel as you type, and search across all channels and servers; both tolerate typos. |
| **[Files and images](Files-and-images)** | Files sent from the clipboard or a file picker, a tab with the files of a channel, images shown in the terminal, attachments in a viewer. |
| **[Channels](Channels)** | Join, create and leave channels, the channel header, members, who is online and who is typing. |
| **[Pinned and saved](Pinned-and-saved)** | Pin a message to its channel or save it for yourself, and list them. |
| **[Scheduled messages](Scheduled-messages)** | Send a message at a time you choose, kept by the server or by turbomost. |
| **[Notifications](Notifications)** | A rule and a sound for each conversation, the message text, click-to-open, an icon in the panel. |
| **[Command line](Command-line)** | `turbomost ctl`: read, answer and schedule from scripts and coding agents. |
| **[Skins and keys](Skins-and-keys)** | 51 skins, and every key in `keymap.ini`. |
| **[Settings and files](Settings-and-files)** | What is kept where, and the environment variables. |

## Getting it

Packages for Debian, Ubuntu, Fedora and Arch Linux come with every
[release](https://github.com/blue-panels/turbomost/releases), and Nix runs it
from the repository:

```sh
sudo apt install ./turbomost_*.deb               # Debian, Ubuntu
sudo dnf install ./turbomost-*.rpm               # Fedora
nix run github:blue-panels/turbomost             # Nix
```

[Installing](Installing) has the rest and the build from source.

## Help inside the program

**F1** lists the keys, **F2** opens the menu with every command and its key,
`man turbomost` is the manual page, and `turbomost --help` lists the options.
