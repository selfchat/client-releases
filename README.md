# selfchat downloads

Private chats, calls and communities, end-to-end encrypted, with no
account, no phone number and nobody in the middle.

selfchat's downloads have moved to
**[selfchat/client's releases page](https://github.com/selfchat/client/releases/latest)**.
This repository keeps a copy of each release for apps from before 0.18.1,
which look for updates here. It will be archived once most apps have
updated.

## First launch

These early builds aren't signed with an Apple or Microsoft certificate yet:

- **Windows:** if SmartScreen says it protected your PC, choose **More info**,
  then **Run anyway**.
- **Mac:** right-click the app, choose **Open**, then **Open** again. If macOS
  says the app is damaged, run `xattr -cr /Applications/selfchat.app` in
  Terminal once.

## Try it with a friend

1. Both of you install selfchat and pick a username.
2. One of you sends the other their friend link (or shows the QR code).
3. The other pastes it in and sends a friend request. Once it's approved,
   your chat opens, encrypted end to end.

Messages go straight from one device to the other. When one of you is
offline, a mailbox holds them until you're back.

## About this repository

This repository holds copies of the installers and the update feed
(`latest.json`). They're built from the source in
[selfchat/client](https://github.com/selfchat/client) by its
[build](https://github.com/selfchat/client/blob/main/.github/workflows/build.yml),
published there, and [copied here](.github/workflows/release.yml)
unchanged.

Found a problem? Open an issue in
[selfchat/client](https://github.com/selfchat/client/issues).

## selfchat's repositories

| Repository | What's in it |
| --- | --- |
| [client](https://github.com/selfchat/client) | The app, for Windows, macOS and Linux |
| [proto](https://github.com/selfchat/proto) | The protocol, shared by the app and every server |
| [mailbox-server](https://github.com/selfchat/mailbox-server) | The mailbox server, which holds your messages while you're offline, and the push relay |
| [community-server](https://github.com/selfchat/community-server) | The community server |
| [gif-relay](https://github.com/selfchat/gif-relay) | The GIF relay |
| [website](https://github.com/selfchat/website) | The landing page and guides |
| [client-releases](https://github.com/selfchat/client-releases), [mailbox-server-releases](https://github.com/selfchat/mailbox-server-releases), [community-server-releases](https://github.com/selfchat/community-server-releases) | Downloads, built from the source by GitHub Actions (you are here) |
