# Reading and writing

## The channel tree

The tree on the left lists the channels of every server, under Public Channels,
Private Channels and Direct Messages, and under the team when a server has
several. With more than one server, each has a branch of its own. Direct
messages are sorted by the latest message.

| Mark | Means |
| --- | --- |
| `❸` | three unread messages addressed to you: direct messages and mentions |
| `⑦` | seven other unread messages |
| `[!]` | the server is not connected |

A green `●` after a name is a person online, a yellow `●` one away, `⊖` one who
does not want to be disturbed, and `○` one offline.

A click or Enter opens a channel; a channel that stays open for a quarter of a
second is marked read on the server. Typing in the tree looks for a channel by
name. **Alt-N** goes to the next channel with unread messages, on any server:
direct messages and mentions first.

**Alt-P** pins the open channel to the top of the tree, in one branch for all
servers, and unpins it again. A pinned channel is not shown at its usual place.

## Messages

The feed shows Markdown: **bold**, *italic*, `code` and code blocks, quotes,
lists, headings and tables. With Lua 5.4 or 5.5 it is drawn by lua-markdown of
mcommander, with tables and code in frames. PgUp and PgDn scroll, and older
messages load when you reach the top. A click selects a message; the mouse
selects text by character, as in an editor.

A yellow line "New messages" stands over the first message you have not read;
**Alt-U** jumps to it. A message quoted by its link is shown in a frame, a link
shows a short address and its page preview, and the attachments of bots and
webhooks are shown in full. A link to a message opens it in turbomost, not in
the browser. **Alt-Left** and **Alt-Right** go back and forward after such a
jump.

| Key | Action |
| --- | --- |
| Enter | send the message |
| Alt-Enter, Shift-Enter | start a new line |
| F3 | open the thread of the selected message |
| F5 | reply to the selected message |
| F4 | edit the selected message, or your last one |
| Up | in an empty composer: edit your last message |
| F8, Delete | delete your message, after a question |
| Ctrl-Insert, Ctrl-C | copy the text of the selected message |
| Alt-R | react to the selected message |
| F6 | insert an emoji |
| F9 | preview the Markdown of what you write |
| Esc | leave the edit, the preview, the thread or the files tab |

The Message menu also marks a channel unread from the selected message, copies
a link to the message or its thread, and pins or saves the message, see [Pinned
and saved](Pinned-and-saved).

## Reactions

Reactions are shown under a message with their counts; yours are in brackets. A
click on one adds yours or takes it away. The row of usual reactions at the
right of the selected message adds one with a click, and `+` opens the emoji
picker. **Alt-R** does the same from the keyboard.

A message of `+:name:` alone reacts to the last message of the channel or of the
open thread, as in the web client.

## The composer

The composer completes what you type: `@` people, `~` channels, `:` emoji, the
custom emoji of the server among them, and `/` the slash commands of the
server. Tab or Enter puts the chosen one, Esc closes the list. People of the
team who are not in the channel are offered after those who are.

A message that begins with `/` is a command of the server, as `/away`. Put a
space before the slash to send such a text as a message.

Ctrl-Left and Ctrl-Right move by words, with Shift to mark them; Ctrl-A marks
all. Ctrl-C and Ctrl-X copy and cut the text you marked.

## Drafts

What you type is kept per channel and per thread while the program runs, and
so is an edit you have not finished.
