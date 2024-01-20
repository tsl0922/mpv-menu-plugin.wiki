[dialog.lua](https://github.com/tsl0922/mpv-menu-plugin/blob/main/lua/dialog.lua) is a simple wrapper of the dialog and clipboard interfaces.

### Features

- pre-defined file filters
- open bluray/dvd iso or dir
- open subtitle files
- open from clipboard

### Usage

To use it, put `dialog.lua` in your mpv `scripts` folder and add these lines to `input.conf`:

```
Ctrl+o      script-message-to dialog open            #menu: Open > Files...
Ctrl+O      script-message-to dialog open-folder     #menu: Open > Folder...
Ctrl+v      script-message-to dialog open-clipboard  #menu: Open > Clipboard
```