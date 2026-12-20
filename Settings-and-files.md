# Settings and files

## Files

| Path | Holds |
| --- | --- |
| `~/.config/turbomost/ini` | the settings below |
| `~/.config/turbomost/token` | the token of the first server |
| `~/.config/turbomost/token-<server>` | the token of each other server |
| `~/.config/turbomost/keymap.ini` | your keys, see [Skins and keys](Skins-and-keys) |
| `~/.config/turbomost/term/$TERM` | the keys learned for this terminal in Options > Learn keys |
| `~/.local/share/turbomost/scheduled.json` | the [scheduled messages](Scheduled-messages) turbomost keeps itself, with copies of their files |
| `~/.cache/turbomost/files` | files you opened, kept for a week |
| `~/.cache/turbomost/http` | large answers of the servers, while they are read |

The token files are readable by you alone; turbomost refuses one that others
can read.

## The settings

turbomost writes the settings itself as you change them in the program. They
are in the section `[turbomost]` of `ini`:

| Key | Value |
| --- | --- |
| `host` | the address of the first server |
| `servers` | the addresses of the others, separated by `;` |
| `skin` | the name of the skin |
| `pinned` | the IDs of the pinned channels, in their order |
| `notify` | the rule of ALL THE OTHERS: `default`, `mentions` or `none` |
| `sound` | the sound of all notifications: a file, or `none` |
| `oauth_client_id` | the OAuth client for `--login-oauth` |
| `notifications` | `false` turns all notifications off |
| `channel_header` | `false` hides the channel header |
| `viewer` | the program that views attachments, as `mcommander -v`; mcommander by default |
| `scheduler` | what sends the [scheduled messages](Scheduled-messages) while turbomost is closed: `systemd`, `cron` or `none` |
| `schedule_morning` | the time of the Tom button, `HH:MM`, 09:00 by default |

The section `[notify]` holds the rule of each marked conversation, by its ID:
`all`, `mentions` or `none`. The section `[sounds]` holds the sound of a
conversation, a file or `none`. The section `[Misc]` holds the settings of the
clipboard, see [Skins and keys](Skins-and-keys#copy-and-paste).

## Environment variables

| Variable | Does |
| --- | --- |
| `TURBOMOST_SKIN` | a skin for this run |
| `TURBOMOST_GRAPHICS` | how images are drawn: `kitty`, `sixel`, `none` or `auto` |
| `TURBOMOST_KITTY_KEYBOARD` | `0` turns off the keyboard protocol of kitty |
| `TURBOMOST_MARKDOWN` | `c` draws Markdown with the code of turbomost instead of lua-markdown |
| `TURBOMOST_LUA_MARKDOWN` | a directory to load lua-markdown from |
| `TURBOMOST_DATADIR` | a directory to read the skins and the system `keymap.ini` from, instead of `/etc/turbomost` |
| `TURBOMOST_LOG_ENABLE`, `TURBOMOST_LOG_FILE` | `1` writes a debug log, to the file named |

## The connection log

Help > Connection log shows the requests turbomost sent to a server and their
answers: the method, the path, the status and the time. It shows neither the
token nor the text of the messages, so it can be attached to a bug report.
