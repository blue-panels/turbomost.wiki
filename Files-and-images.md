# Files and images

## Sending

**Ctrl-V** pastes what the clipboard of the desktop holds: an image or files are
attached to the message, text goes into it. **Alt-A** picks a file with a file
chooser. The files wait on the frame of the composer until Enter sends them with
the message, or Esc removes them.

Images in the clipboard are read with `xclip` under X and `wl-paste` under
Wayland. A pasted image is shown for a moment over the bottom right of the
messages, so you can see what you are about to send.

## Receiving

The feed names the files of a message. A click, or **Alt-O** on the selected
message, opens a file:

- images, video, sound, PDF and plain text open when the file is what its name
  says it is;
- any other file is offered to be saved in your Downloads folder, because files
  come from other people.

Message > View file (F3 on the Files tab) shows an attachment inside the
terminal, in the viewer of mcommander: text, JSON, PDF, archives and the rest
that mcommander views, with `less` for text when mcommander is not installed.
`viewer` in the [settings](Settings-and-files) names another program, such as
`mcommander -v`.

Files you open are kept in `~/.cache/turbomost/files` for a week.

## Images in the terminal

In a terminal that draws images, kitty or one with sixel, an image opens in a
window over the chat. Enter opens it in a program instead, and any other key
closes it. Sixel needs `chafa`. Under screen and tmux images are not drawn.

![An image from a message, shown in kitty](https://raw.githubusercontent.com/wiki/blue-panels/turbomost/assets/picture.png)

`TURBOMOST_GRAPHICS` chooses the way: `kitty`, `sixel`, `none`, or `auto` to
ask the terminal.

## The files of a channel

**Alt-F**, or the Files tab on the frame of the messages, lists the files of the
loaded messages, the newest first; older messages load while there is room. Type
letters to filter the names, press Enter to open a file, and **F5** to go to the
message it came with.

When an image is open from this list, the arrow keys show the previous and the
next image in the same window, skipping other files.
