# Command line

`turbomost ctl` reads Mattermost conversations, prepares replies and schedules
messages from the command line, for scripts and for coding agents such as
Claude Code and Codex. It runs without a screen, does not need turbomost to be
open, uses its servers and tokens, and does not mark anything as read.

```sh
turbomost ctl read https://host/team/pl/POST_ID      # a thread, with links and files
turbomost ctl draft ~release --text "Done"           # a reply kept as a draft
turbomost ctl schedule @anna --at "tomorrow 09:00" --text "Hi"
turbomost ctl mentions --since 1d --json
```

A conversation is a link copied in turbomost or the web client, `~channel` or
`@user`.

| Commands | What they do |
| --- | --- |
| read | the messages of a channel or a thread, with the links and the files |
| draft, send | a reply kept as a draft, or sent; without `--yes` and a terminal, `send` keeps a draft |
| edit, react | an edit of your message, a reaction |
| schedule, scheduled, reschedule, unschedule | messages sent later |
| mentions, search, unread, threads | what to read |
| mark-read | marks a conversation read |
| pinned, saved, pin, save | pinned and saved messages |
| who, status | a person, your status |
| watch | the messages as they come, a line each |

`turbomost ctl help` lists the commands and their options. The full guide is
[doc/ctl.md](https://github.com/blue-panels/turbomost/blob/main/doc/ctl.md).
