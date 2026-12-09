# Demo recordings

The GIF on the [home page](Home) and the image in [Files and
images](Files-and-images) are kept in `assets/` of this wiki, which is a
repository of its own, so that the code of turbomost does not carry them.

They are recorded on made-up data: a fake Mattermost server with invented
people, channels and messages. Nothing comes from a real server. The tools are
in [`maint/demo`](https://github.com/blue-panels/turbomost/tree/main/maint/demo)
of the repository, and record them again after the interface changes:

```sh
git clone https://github.com/blue-panels/turbomost.wiki.git
maint/demo/record.py turbomost.wiki/assets/overview.gif
maint/demo/record.py --screenshot turbomost.wiki/assets/picture.png
cd turbomost.wiki && git add assets && git commit -m "Record the demo again" && git push
```
