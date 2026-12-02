---
title: Date picker (VSCode)
tags: vscode calendar vscode-snippet
toc: true
---
> Insert today’s date when typing // in CHANGELOG.md - [ChatGPT](https://chatgpt.com/share/698868ff-066c-800d-b765-718d66d041fa)

## [By Adding Snippet](https://chatgpt.com/share/698868ff-066c-800d-b765-718d66d041fa)

<div class="encart blue" markdown="1">

[VS Code snippets cannot directly invoke commands.](https://chatgpt.com/share/6989b137-0860-800d-b2a8-18408a7234ed)
Alternative is to either
- generate text for a command and wait user validation
- use [keybinding](https://chatgpt.com/share/6989d507-e544-800d-9157-ccc95990a927) instead (which can run a command)

</div>

`Ctrl+Shift+P` → Preferences: Configure Snippets
Choose markdown

{% highlight json %}
{
  "Insert current date": {
    "prefix": "//",
    "body": ["${CURRENT_YEAR}-${CURRENT_MONTH}-${CURRENT_DATE}"],
    "description": "Insert current date"
  }
}
{% endhighlight %}

Then typing // then Tab in CHANGELOG.md inserts: current date.

<div class="encart blue" markdown="1">
Notes: you can have this setup global or [per project](https://chatgpt.com/share/6b00103a-98fc-83eb-9974-1c52538d4223)

Which can be helpful when sharing them accross host
</div>

## With Extension

cf [my own](https://github.com/yduf/Calendar?tab=readme-ov-file#calendar)
- include snippets above
- provide calendar interface for insert & edit

