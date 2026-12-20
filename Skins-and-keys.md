# Skins and keys

## Skins

Options > Skin... lists the 51 skins and shows each as the cursor moves to it;
Enter keeps one, Esc goes back. The choice is saved as `skin` in the
[settings](Settings-and-files); `TURBOMOST_SKIN` overrides it for one run.

The skins are those of mcommander, with colors of their own for the chat: the
names, the times, the quotes, the code, the composer and the stripes of the
thread list (`threadline1`, `threadline2`). The marks of the chat are skin keys
too: `chat-info-char` for `[i]`, `chat-pinned-char` and `chat-saved-char` for
pinned and saved messages. A skin is a text file, and
`/usr/share/turbomost/skins/README.txt` describes the format.

## Keys

F1 lists the keys, and every menu entry shows its key. The keys are read from
`keymap.ini`, first that of the system in `/etc/turbomost`, then yours in
`~/.config/turbomost/keymap.ini`, which only needs the keys you change:

```ini
[chat]
Delete = f8; delete
PinChannel = alt-p; ctrl-p
```

The sections are `[chat]` for the window, `[feed]` for scrolling the messages,
`[emoji]` for the emoji picker, and those of the dialogs, menus, inputs and
lists of mcommander.

Commands of `[chat]`:

| Command | Default keys |
| --- | --- |
| Help, Menu, Quit | F1, F2, F10 |
| Thread, Edit, Reply | F3, F4, F5 |
| Emoji, Preview | F6, F9 |
| Search, SearchAll | F7, Shift-F7 |
| Copy, Cut, Delete | Ctrl-Insert and Ctrl-C, Shift-Delete and Ctrl-X, F8 and Delete |
| NewLine | Alt-Enter, Shift-Enter |
| NextUnread, NewMessages | Alt-N, Alt-U |
| PinChannel, Members, Threads | Alt-P, Alt-M, Alt-T |
| React | Alt-R |
| HistoryBack, HistoryForward | Alt-Left, Alt-Right |
| PasteAny, Attach, OpenFile, Files | Ctrl-V, Alt-A, Alt-O, Alt-F |
| Cancel, Enter, Tab | Esc, Enter, Tab |

These have no key by default and can be given one: Skin, ConnectionLog,
NotifyRules, SignIn, RemoveServer, JoinChannel, NewChannel, DirectMessage,
LeaveChannel, FollowThread, MarkUnread, ViewFile, MyStatus, ScheduleMessage,
Scheduled, Mentions, CopyLink, CopyThreadLink, CopyChannelLink, ChannelInfo,
EditHeader, ShowHeader, PinMessage, SaveMessage, PinnedMessages, SavedMessages.

## Keys the terminal sends

If a key does nothing, Options > Learn keys asks you to press it and keeps what
your terminal sends, in `~/.config/turbomost/term/` in a file for each `$TERM`.

## Copy and paste

Copying works as in mcommander. A copy goes to the clipboard of the terminal
with the OSC 52 sequence, which needs no program and works over ssh;
`clipboard_osc52=false` in `[Misc]` turns it off. `clipboard_store` and
`clipboard_paste` in `[Misc]` name shell commands that store and read the
clipboard instead.
