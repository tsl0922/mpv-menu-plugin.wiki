[dialog.lua](https://github.com/tsl0922/mpv-menu-plugin/blob/main/lua/dialog.lua) is a simple wrapper of the dialog and clipboard interfaces.

### Features

- pre-defined file filters
- open bluray/dvd iso or dir
- open subtitle files
- open from clipboard
- add files to video/audio/sub track
- add files to playlist

### Usage

To use it, put `dialog.lua` in your mpv `scripts` folder and add these lines to `input.conf`:

```
Ctrl+o      script-message-to dialog open            #menu: Open > Files...
Ctrl+O      script-message-to dialog open-folder     #menu: Open > Folder...
Ctrl+v      script-message-to dialog open-clipboard  #menu: Open > Clipboard
_           script-message-to dialog add-playlist    #menu: Open > Add To Playlist...

_           script-message-to dialog add-sub         #menu: Tracks > Add Subtitle
_           script-message-to dialog add-video       #menu: Tracks > Add Video
_           script-message-to dialog add-audio       #menu: Tracks > Add Audio
```