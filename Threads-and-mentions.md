# Threads and mentions

## A thread beside the channel

**F3** opens the thread of the selected message beside the channel, or over it
in a narrow terminal. **Tab** moves the composer between the thread and the
channel, and Esc closes the thread. `>>> N reply` under a message tells that it
has a thread; a click on it opens the thread. Drag the frame between them to
make the thread wider or narrower.

The `[i]` on the frame of the thread opens its menu:

| Item | Does |
| --- | --- |
| Open in channel | shows the first message of the thread in its channel |
| Copy link | copies the link of the thread |
| Mark as unread | marks the thread unread from the selected reply, or from the last one |
| Save or unsave | saves the first message of the thread, see [Pinned and saved](Pinned-and-saved) |
| Follow or unfollow | follows the thread, or not any more |

A thread marked unread stays unread while it is open, and is read when you open
it again.

## Threads you follow

**Alt-T**, View > Threads you follow, or Threads in the channel tree, shows the
threads you follow in place of the messages, as the web client does. Each
thread takes two lines: the author, the channel, the first message and the time
of the last reply; then the initials of those who replied and `>>> reply N`.
`●` marks a thread with unread replies, and a count one with mentions of you.
The lines are in zebra stripes, set by `threadline1` and `threadline2` of the
skin.

`[ Unread ]` and `[ All ]` on the frame choose which threads are listed. Enter
or a click opens a thread beside the list. With nothing written in the
composer, Up, Down, PageUp and PageDown move through the list, and Enter opens
the selected thread.

The list needs a server with collapsed reply threads turned on.

## Recent mentions

View > Recent mentions lists the messages that mention you on all servers,
newest first: by your username, your mention keywords and the groups you are
in. `●` marks a mention you have not read yet, and the footer counts them.
Enter opens the message in its channel.

A search finds a limited number of messages for each word; when a server has
more, or does not answer, the footer tells how many servers were not searched
in full.
