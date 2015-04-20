### Commands
* Command+Shift+P -> Package Control
* Option+Command+Select -> Select Column
* Right click in the file -> Reveal in Side Bar
* View → Side Bar → Show Open Files
* [Key Bindings](http://docs.sublimetext.info/en/latest/reference/key_bindings.html): Saved as /Library/Application Support/Sublime Text 3/Packages/User/Default.sublime-keymap
```javascript
[{
	"keys": ["ctrl+alt+s"],
	"command": "reveal_in_side_bar"
}]
```
* UI Beautify: Consolas/Monaco (/Library/Application Support/Sublime Text 3/Packages/User/Preferences.sublime-settings)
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
### Plugins
* [jsFormat](https://github.com/jdc0589/JsFormat)
* [Git Gutter](http://www.jisaacks.com/gitgutter)
* [SublimeLinter](http://sublimelinter.readthedocs.org/en/latest/index.html) / [jshint](https://github.com/SublimeLinter/SublimeLinter-jshint) / [jscs](http://jscs.info/) / [jsxhint](https://github.com/SublimeLinter/SublimeLinter-jsxhint) / [html-tidy](https://github.com/SublimeLinter/SublimeLinter-html-tidy)
* [BracketHighlighter](https://github.com/facelessuser/BracketHighlighter)

***Note: Some plugins need restart to take effect.***
```javascript
// jsFormat User Setting
{
    "indent_size": 2,
    "indent_char": " ",
    "eol": "\n",
    "indent_level": 0,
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