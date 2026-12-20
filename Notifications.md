# Notifications

turbomost shows desktop notifications for new messages, with a sound, while it
runs. It does not notify of the conversation you have open, or of your own
messages.

## The table

Channel > Notifications..., also in the `[i]` menu of a channel, shows, in one place, what
notifies:

```
On │Conversation        │Notifies of     │Sound
[ ]│ALL THE OTHERS      │Nothing         │
[x]│SOUND               │Usual           │
[x]│maria.lopez         │Every message   │No sound
[x]│release             │Every message   │Usual
```

- **ALL THE OTHERS** is the rule of every conversation not listed below it:
  *Mentions only* (the default), *Direct messages, mentions*, or *Nothing*.
- **SOUND** is the sound of all notifications.
- Below them are the conversations you marked, each with a rule of its own.

| Key | Action |
| --- | --- |
| Insert | mark one more conversation; the list starts at the one that is open |
| Space | turn the row on or off |
| Enter | change its rule |
| F4 | change its sound |
| Delete | turn it off |
| Letters | find a conversation |

The rules of a conversation are *Every message*, *Mentions only*, *Nothing*,
or *As the others*. In a direct message every message counts as a mention to
the server, so *Mentions only* there means a message that names you: `@you`,
`@all`, `@channel` or `@here`.

To hear only from a few conversations, set ALL THE OTHERS to *Nothing* and mark
those conversations with *Every message*.

## Sounds

Enter on SOUND, or F4 on a conversation, opens the list of the sounds of the
desktop. The sound under the cursor plays as you move, Enter keeps it, and Esc
keeps the old one. *Another file...* takes an `ogg`, `oga` or `wav` file, and
*No sound* leaves only the notification. turbomost plays the sounds with
`canberra-gtk-play`.

## What a notification says

The title is the conversation; the text is the message, whole when it is shorter
than 299 characters, its beginning otherwise. In channels it starts with the
name of the author.

A click on a notification opens its conversation, or the thread of a reply, and
brings the window of the terminal to the front. With several tabs in kitty,
switch to the tab yourself, or use `turbomost-kitty`, which has a window of its
own.

## The icon in the panel

turbomost puts an icon in the panel of the desktop. It shows a red dot when a
conversation that notifies has unread messages. Its menu opens the window or
quits.

## Notes to yourself

Your own messages do not notify, with one exception: in the conversation with
yourself, set to *Every message*, a message you write on another device, such as
your phone, notifies.
