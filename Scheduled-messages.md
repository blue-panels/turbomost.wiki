# Scheduled messages

A scheduled message is sent at a time you choose, to the channel or thread
where you wrote it, with its attachments.

Write the message, choose Message > Schedule message..., set the time and the
date, and press Enter. The buttons `+15m`, `+1h`, `+1d` and `Tom` fill in the
time; `Tom` is tomorrow at `schedule_morning` of the settings, 09:00 by
default.

View > Scheduled messages, or Scheduled in the channel tree, lists them, the
next one first:

| Key | Action |
| --- | --- |
| Enter | edit the text |
| F4 | change the time |
| F5 | send now |
| F8 | delete |

## Who sends them

A server that supports scheduled posts keeps them and sends them itself.

With another server, turbomost keeps them in
`~/.local/share/turbomost/scheduled.json` and sends them with
`turbomost --send-scheduled`, which needs no screen:

- while turbomost is open, it starts that itself at the right time;
- while it is closed, a systemd user timer does, or cron with
  `scheduler = cron` in the settings;
- with `scheduler = none`, only while turbomost is open. Quitting then asks
  whether to quit with messages still to be sent.

The full guide is
[doc/scheduled-messages.md](https://github.com/blue-panels/turbomost/blob/main/doc/scheduled-messages.md).
