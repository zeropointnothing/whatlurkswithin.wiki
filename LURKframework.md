# What is the LURKframework?

The LURKframework is the set of utilities that powers WHAT LURKS WITHIN. They are written entirely in Python and exist within the `wlw.utils` directory.

**This page contains info on how to utilize the LURKframework, and is intended for developers or those interested in the inner-workings of WLW.**

# Modules

The LURKframework is split into several module. A module refers to the entire file within the LURKframework `utils` folder.

Most of this documentation can be found directly within the LURKframework's code, and can be used with an intelligent code editor to guide you along the way.

## Main

The Main module `main.py` is a special module, located in the top-level directory of the repository.

It has several jobs, but here are the most important:

### 1. Import Context

For ease of use and simplicity, the LURKframework has an import scheme of `wlw.utils.<module_name>`/`wlw.game.<chapter_name>`. However, in order for this to work and be consistent throughout development, an import context must be set. Python determines this context by the 'main' module, AKA the one that is run first. Every other module will follow that context, regardless of where it is.

Because the Main module is located in the same directory as the `wlw` folder, it properly sets the scheme to what we want.

### 2. Curses Initialization

The LURKframework relies on the Curses module to render text onto the screen. This module needs to be initialized before it can be used by any other module.

### 3. Error Handling

The Main module acts as a 'loader', allowing any exceptions thrown within its `game_loop` to be raised cleanly after running shutdown tasks.

### 4. Rendering

The Main function connects all Chapters to Curses, rendering character speech, names, options, and more! This is the most important and most complex part of the Main module, and is part of the reason why it lives outside of the LURKframework's `utils` folder.

### 5. Game Loop

The Main function is responsible for loading, then playing all properly constructed Chapter files within the `wlw.game` directory in the correct order.

## Manager

The Manager is a very important module that allows the LURKframework to remember important information about characters, game variables, and more.

It is initialized by providing a save file location like so:
```python
from wlw.utils.manager import Manager
manager = Manager('save.dat')
```

### (property) characters

The `characters` property is a list that contains all of the Character classes (see [Wiki:LURKframework/Characters](##Character) the Manager is aware of.

### (property) persistent

The `persistent` property is a special dictionary that can be used to set persistent variables.

Within the game loop (see [Wiki:LURKframework/Main/Game Loop](###5._Game_Loop)), every Chapter class (see [Wiki:LURKframework/Chapter](##Chapter)) is initialized separately. Because of this, they each contain their own context and variables. However, each Chapter is also passed the Manager instance, allowing them to all access the same data stored in the `persistent` property.

Additionally, persistent data is saved to disk, allowing these variables to be reloaded with the rest of the game on game load.