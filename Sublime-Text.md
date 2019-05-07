### GFW
* Preferences > Package Settings > Package Control > Settings – User
```js
{
  "http_proxy": "http://proxy.domain.com:8080"
}
```

### Commands
* Command+Shift+P -> Package Control
* Command+P -> Quick Locate File
* Option+Command+Select -> Select Column
* Right click in the file -> Reveal in Side Bar
* View → Side Bar → Show Open Files
* [Key Bindings](http://docs.sublimetext.info/en/latest/reference/key_bindings.html): Preferences -> Key Bindings - User
```javascript
[{
	"keys": ["ctrl+alt+s"],
	"command": "reveal_in_side_bar"
}]
```
* UI Beautify: Consolas/Monaco (Preferences -> Settings - User)
```javascript
{
	"font_face": "Consolas",
	"font_size": 16,
	"line_padding_bottom": 0,
	"line_padding_top": 0,
	"highlight_line": true,
	"highlight_modified_tabs": true,
	"fade_fold_buttons": false,
	"word_wrap": true,
	"bold_folder_labels": true,
	"draw_white_space": "all"
}
```
* Suggested Fonts: `Operator Mono`, [Use FiraCode Font](https://github.com/tonsky/FiraCode)

### Plugins
* [AutoFileName](https://github.com/BoundInCode/AutoFileName)
* [Git Gutter](http://www.jisaacks.com/gitgutter)
* [SublimeLinter](http://sublimelinter.readthedocs.org/en/latest/index.html) / [eslint](https://github.com/roadhump/SublimeLinter-eslint) [eslint-config-airbnb](https://www.npmjs.com/package/eslint-config-airbnb-base) / [jshint](https://github.com/SublimeLinter/SublimeLinter-jshint) / [jscs](http://jscs.info/) / [jsxhint](https://github.com/SublimeLinter/SublimeLinter-jsxhint) / [html-tidy](https://github.com/SublimeLinter/SublimeLinter-html-tidy)
* [babel](https://github.com/babel/babel-sublime) `Preferences -> Color Scheme -> Babel`
* [BracketHighlighter](https://github.com/facelessuser/BracketHighlighter)
* [ESLint-Formatter](https://github.com/TheSavior/ESLint-Formatter)

* [TerminalView](https://github.com/Wramberg/TerminalView)
* [JavaScript Enhancements](https://github.com/pichillilorenzo/JavaScriptEnhancements)
* [jsFormat](https://github.com/jdc0589/JsFormat)

***Note: Some plugins need restart to take effect.***
```javascript
// jsFormat User Setting
{
    "indent_size": 2,
    "indent_char": " ",
    "eol": "\n",
    "indent_level": 0,
    "indent_with_tabs": false,
    "preserve_newlines": true,
    "max_preserve_newlines": 10,
    "jslint_happy": false,
    "space_after_anon_function": false,
    "brace_style": "collapse",
    "keep_array_indentation": false,
    "keep_function_indentation": false,
    "break_chained_methods": false,
    "unescape_strings": false,
    "wrap_attributes": "auto",
    "wrap_attributes_indent_size": 4,
    "end_with_newline": true
}
```
```javascript
// SublimeLinter.sublime-settings
{
    // "debug": true,
    "paths": {
        "linux": [],
        "osx": [
          "~/.nvm/versions/node/v8.9.0/bin"
        ],
        "windows": []
    },
    "linters": {
        "eslint": {
            "env": {
                "PATH": "/Users/lahvey/.nvm/versions/node/v8.9.0/bin"
            }
        }
    }
}
```
```javascript
// .jscsrc options
{
      "preset": "airbnb",
      "esnext": true
}
```
### Theme
* [Soda](http://buymeasoda.github.io/soda-theme/)
* [Spacegray](http://kkga.github.io/spacegray/)
* [Solarized](http://ethanschoonover.com/solarized/)
* [Base16](https://github.com/chriskempson/base16-textmate)
* [Material Theme](https://github.com/equinusocio/material-theme)
* [Material Theme — Appbar]((https://github.com/equinusocio/material-theme-appbar)

### Issues
* [Fix high CPU usage](http://hampuspersson.se/2014/06/fix-high-cpu-usage-by-sublime-text)