# Pinned and saved messages

A **pinned** message is pinned to its channel: everyone in the channel sees the
pin. A **saved** message is saved for you alone, to come back to later.

| Command | Where |
| --- | --- |
| Pin or unpin | Message menu |
| Save or unsave | Message menu; the `[i]` of a thread saves its first message |
| Pinned messages | Channel menu, and the `[i]` of the channel: those of the open channel |
| Saved messages | View menu: those of all servers |

A pinned message shows `📌` and a saved one `⚑` at the right of the line with
its author. The skin keys `chat-pinned-char` and `chat-saved-char` change them.

In both lists Enter opens the message in its channel.

What you save on another device shows here too. When the server refuses a pin
or a save, the mark goes back to what the server has.

From the command line: `turbomost ctl pinned`, `saved`, `pin` and `save`, see
[Command line](Command-line).
