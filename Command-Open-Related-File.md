# Open related file command
This command is a simple way to switch between your HTML and typescript or javascript source file.
It can be activated by performing ```ctrl+shift+p``` to open the command pallet and searching for it. 

![aurelia open related file command](https://raw.githubusercontent.com/aurelia/vscode-extension/master/images/aurelia-related-file-command-ctrl-shift-p-command.png)

By default, the command is not attached to a key binding, but you can set one yourself by configuring it:

Go to ```File / Preferences / Keyboard Shortcuts```

![keyboard shortcuts](https://raw.githubusercontent.com/aurelia/vscode-extension/master/images/preferences-keyboard-shortcuts.png)

And add the following section in the right side (keybindings.json) of the JSON document that opens.
```
[
    {   
        "key": "alt+r",
        "command": "extension.auOpenRelated",
        "when": "editorFocus" 
    }
]
```
You can modify the key property to configure it to another key mapping