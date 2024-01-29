> [!TIP]
> - Want a usable full config example? [Check this gist](https://gist.github.com/tsl0922/8989aa32994b0448a2652ee260348a35).
> - You may define custom keywords and update menu with [message](https://github.com/tsl0922/mpv-menu-plugin/wiki/Scripting#update-keyword-json).

### input.conf

The menu syntax is similar to [mpv.net](https://github.com/mpvnet-player/mpv.net), with some enhancements:

- define menu title after `#menu:`
  - define separator with `-`
  - split title with `>` to define submenus
  - use `#@keyword` to display selection menu for:
    - `#@tracks`: track list (video/audio/subtitle)
      - `#@tracks/video`: video track list
      - `#@tracks/audio`: audio track list
      - `#@tracks/sub`: subtitle list
      - `#@tracks/sub-secondary`: subtitle list (secondary)
    - `#@chapters`: chapter list
    - `#@editions`: edition list
    - `#@audio-devices`: audio device list
    - `#@playlist`: playlist
    - `#@profiles`: profile list
  - use `#@state=<expr>` to update menu state:
    - `<expr>` is like the `profile-cond` option in [Conditional auto profiles](https://mpv.io/manual/master/#conditional-auto-profiles)
    - the result of `<expr>` should be comma seprated state string
    - supported states: `checked` / `disabled` / `hidden`
- use `_` if no keybinding
- use `ignore` if no command

```
Ctrl+a  show-text foobar    #menu: Foo > Bar
_       ignore              #menu: -
_       ignore              #menu: Tracks #@tracks
_       ignore              #menu: Chapters #@chapters
_       ignore              #menu: Editions #@editions
_       ignore              #menu: -
_       cycle mute          #menu: Audio > Mute #@state=(mute and 'checked')
_       ignore              #menu: Audio > Devices #@audio-devices
```

Add a keybinding to trigger the menu (required):

```
MBTN_RIGHT script-message-to menu show
```

> [!NOTE]
> - If you changed the dll name, `script-message-to` target and conf file name should apply too.
> - If the menu doesn't always show on mouse click, Rename other scripts that used the `menu` name.
>
> If both `menu.dll` and `menu.lua` exists in scripts folder, one of it may be named with `menu2` by mpv,
> `script-message-to menu show` will break when it happens on `menu.dll`.

### ~~/script-opts/menu.conf

- `load=no`: Disable menu load on startup.
- `uosc=yes`: Enable [uosc](https://github.com/tomasklaen/uosc#syntax) menu syntax support.

### ~~/script-opts/dyn_menu.conf

- `max_title_length=80`: Limits the title length in dynamic submenu, set to 0 to disable.
- `max_playlist_items=20`: Limit the playlist items in submenu, set to 0 to disable.