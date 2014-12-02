# Packages

## Install Package Manager

1. `View > Show Console` 把 Sublime Console 叫出來
2. 把 https://sublime.wbond.net/installation 給的適合的版本的安裝指令貼進去執行

## Theme & Color Scheme

* [Seti_UI](https://sublime.wbond.net/packages/Seti_UI) (Theme, 目前最推薦)
* [Railscasts Extended](https://sublime.wbond.net/packages/Railscasts%20Extended) (Color Scheme, 目前推薦, 黑底暖色為主)
* [Tomorrow Night Bright 改](https://github.com/ascendbruce/sublime-tomorrow-theme) (Color Scheme, 需手動安裝, 黑底冷色為主)

## 推薦的 Packages

有些不見得大家都要裝

* Alignment
* All Autocomplete
* ApplySyntax
* BeautifyRuby
* BracketHighlighter
* ColorPicker
* CTags
* Emmet
* ERB Snippets
* Git
* GitGutter
* GitHubinator
* Haml
* Markdown Preview
* PackageResourceViewer
* PlainTasks
* Rails Developer Snippets
* Rails Latest Migration
* Rails Migrations List
* Related Files
* RSpec
* Ruby Debugger
* Sass
* Seti_UI
* SideBarEnhancements
* SmartMarkdown
* Sublimall
* SublimeCodeIntel
* SublimeREPL
* TrailingSpaces

# Package Settings

## BracketHighlighter

打開 Preferences > Packages Settings > Bracket Highlighter > Bracket Settings - User

``` json
{

    "brackets": [
        // Ruby conditional statements
        {
            "name": "ruby",
            "open": "((?:(?<=^)|(?<==))\\s*\\b(?:if|begin|case)\\b|^\\s*\\b(?:case|for|until|unless|while|class|module|def\\b[\\p{Ll}\\p{Lu}]*)|\\bdo)\\b",
            "close": "\\b(end)\\b",
            "style": "default",
            "scope_exclude": ["string", "comment"],
            "plugin_library": "bh_modules.rubykeywords",
            "language_filter": "whitelist",
            "language_list": ["Ruby", "RSpec", "Ruby on Rails"],
            "enabled": true
        }
    ],

    "bracket_styles": {

        "default": {
            "icon": "",
            "color": "brackethighlighter.default",
            "style": "outline"
        },

        "unmatched": {
            "icon": "question",
            "style": "outline"
        },
        "curly": {
            "icon": ""
        },
        "round": {
            "icon": ""
        },
        "square": {
            "icon": ""
        },
        "angle": {
            "icon": ""
        },
        "tag": {
            "icon": "",
            "style": "outline"
        },
        "single_quote": {
            "icon": ""
        },
        "double_quote": {
            "icon": ""
        },
        "regex": {
            "icon": ""
        }
    }
}
```

## CTags

http://ascendbruce.logdown.com/posts/179064-sublime-text-integration-with-ctags

## ERB `end` tag 衝突問題

參考 [ERB-Sublime-Snippets 的 Resolve conflicting tab trigger 一節](https://github.com/matthewrobertson/ERB-Sublime-Snippets#resolve-conflicting-tab-trigger)

## GitGutter

打開 Preferences > Packages Settings > Bracket Highlighter > GitGutter Settings - User

``` json
{
  "non_blocking": true,
  "show_markers_on_untracked_file": true
}
```

# Preferences > Key Bindings - User 

``` json
[
	{"keys": ["super+shift+r"], "command": "reveal_in_side_bar"},
	{"keys": ["ctrl+shift+r"], "command": "reindent" , "args": {"single_line": false}}
]
```

# Preferences >  Settings - User

``` json
{
	"Seti_no_bar_undertabs": true,
	"Seti_tabs_small": true,
	"color_scheme": "Packages/Railscasts Extended/Railscasts Extended.tmTheme",
	"detect_slow_plugins": false,
	"ensure_newline_at_eof_on_save": true,
	"file_exclude_patterns":
	[
		".DS_Store",
		".tags",
		".tags_sorted_by_file",
		".gemtags"
	],
	"find_selected_text": true,
	"font_face": "Source Code Pro",
	"font_size": 13.0,
	"highlight_line": true,
	"ignored_packages":
	[
		"Vintage"
	],
	"indent_guide_options":
	[
		"draw_normal",
		"draw_active"
	],
	"match_brackets": false,
	"rulers":
	[
		80,
		120
	],
	"scroll_past_end": true,
	"show_full_path": true,
	"tab_size": 2,
	"theme": "Seti.sublime-theme",
	"translate_tabs_to_spaces": true,
	"trim_trailing_white_space_on_save": true,
	"wide_caret": true
}
```