# AppyTappy wiki

AppyTappy watches the windows of other programs on your Windows PC and acts
when something in them changes, such as pausing your music when a progress bar
fills up. New to it? Start with [Getting started](Getting-started).

## User guide

- [Getting started](Getting-started): install AppyTappy, make your first
  automation, what AppyTappy keeps, update, and uninstall.
- [Applications](Applications): how AppyTappy recognizes a program's
  window, the anti-cheat setting, and the picture-in-picture panel that shows
  your values as AppyTappy reads them.
- [Values](Values): what AppyTappy reads from a window, and the four ways it
  can read it.
- [References](References): how AppyTappy knows an application's
  characters, which its number values read with.
- [Automations](Automations): what to do, and when.
- [Drafts](Drafts): keep something unfinished and finish it later.
- [Sharing](Sharing): export applications, values, and references to a
  file, and import a file someone shared.
- [Settings](Settings): starting with Windows, the screenshot shortcut, and
  how often values are read.
- [Debug page](Debug-page): what AppyTappy is doing, its logs, and a debug
  bundle to share when something goes wrong.
- [The tray icon](The-tray-icon): turn automations off and on, and see
  which ones run.
- [Troubleshooting](Troubleshooting)

## Developer docs

These pages explain how AppyTappy works and why it is built this way.

- [Architecture](Architecture): the two programs, the crates, the runtime's
  threads and lifecycle, the tray, files, anti-cheat enforcement, why the
  setup app uses Tauri, and unsafe code.
- [Setup app](Setup-app): window matching, saved file formats, the
  pictures it keeps, the page's generated types, and running the setup app
  from source.
- [Screen regions](Screen-regions): the checks, read intervals, capture, and
  where AppyTappy uses a text reader and where it does not.
- [Rules](Rules): conditions, firing and re-arming, cooldowns, undo,
  and how the engine evaluates them.
- [Actions](Actions): media, volume, key press, open, and sound actions,
  and how putting back works.
- [Trace](Trace): the runtime trace, its file format, and what recording
  costs.
- [Installer](Installer): what the installer does, builds, the release
  workflow, updates and the update key, and winget.
- [State machines](State-machines): the implicit state machines in the
  runtime and the setup app, and where each can fail.

## Contributing

- [Development](Development): getting set up, test builds, the MCP
  investigation server, and how `wiki/` publishes to this wiki.
- [Rust standards](Rust-standards): how the Rust checks work, mutation
  testing, and their limits.
