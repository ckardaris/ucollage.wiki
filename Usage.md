## Usage

### Supported Actions
`ucollage` supports a wide range of actions that you can perform on your images and can be
extended to do almost anything. Each action represents a path you can take inside `ucollage`.
For example some of these are are:
- changing the sort order of the images
- renaming images
- sending images to the `Trash` folder
- etc.

Checkout out the [default keybindings](https://github.com/ckardaris/ucollage/wiki/Usage#the-default-keybindings) to discover all the currently supported native actions.

### Normal Mode
The `Normal` mode takes its name and inspiration from the `vim` normal mode. The user is able to
use shortcuts in order to achieve the above actions.
A `Normal` mode key sequence consists of an optional prefix (when that is supported for an action) followed by the keybinding
of the desired action.

#### The `prefix`
Unlike `vim` where the prefix in the general case serves as a counter, in `ucollage` the purpose
of the prefix is to inform the program about the images that should be used/affected by the
performed action. Each image in view is assigned an index starting from `1` and the user can input
a space separated list of indices as the current action prefix.

For example in order to select images 1 and 4 in `Normal` mode the user can press
`1` `└─┘` `4`. The visual confirmation of the selection exists in the form of an info line where
the selected indices will be displayed inside parentheses, like `(1 4)`. It is possible to alter
the current selection of indices simply by erasing the current numbers and writing new ones.

##### Special Cases
`*` selects all images of the current view<br>
`**` selects all images opened by the program<br>
`;` selects all the tagged images<br>
`#` selects the last selected images

#### The `action`
When you are ready with the prefix, you can begin typing the action keybinding, which should
consist of letters. For example in order to tag the selected images one can type `t` `i` after the
prefix.

#### The default `keybindings`

Actions where the `prefix` is not meaningful
Key             | Action
----------------|-------
`Backspace`     | exit monocle mode
`:`             | enter command mode
`.`             | repeat last action
`n or →`        | get next batch of images
`N or Shift + →`| get last batch of images
`p or ←`        | get previous batch of images
`P or Shift + ←`| get first batch of images
`tp`            | toggle exec prompt
`tn`            | toggle filenames on screen
`ss`            | set sort type
`tr`            | toggle reverse sort
`su`            | set ueberzug scaler
`q`             | quit

The majority of the actions need a prefix to work. If the user does not type one, then in most
cases the user will be asked to type one afterwards. In that case a message will be shown,
describing the action, followed by a `#` that implies the need for inputting indices.
The only case a prefix is implied is when
changing the grid dimensions. Column `No-Prefix summarizes that behavior.
Default`.
Key                   | Action                                         | No-Prefix Default
----------------------|------------------------------------------------|------------------
`prefix` `sg`         | set grid size                                  | ask for input  *
`prefix` `-`          | decrease both the numbers of columns and lines | 1
`prefix` `+ or =`     | increase both the numbers of columns and lines | 1
`prefix` `h`          | decrease number of columns                     | 1
`prefix` `j`          | decrease number of lines                       | 1
`prefix` `k`          | increase number of lines                       | 1
`prefix` `l`          | increase number of columns                     | 1
`prefix` `ci`         | rename images                                  | ask for input  *
`prefix` `di`         | move images                                    | ask for input  *
`prefix` `u`          | undo edits of images                           | ask for input  *
`prefix` `Ctrl + r`   | redo edits of images                           | ask for input  *
`prefix` `gi`         | enter monocle mode; go to image                | ask for input  *
`prefix` `ti`         | tag images                                     | ask for input  *
`prefix` `wi`         | save edits of images                           | ask for input  *
`prefix` `dt`         | untag images                                   | ask for input  *
`prefix` `xi`         | execute different commands for each image *    | ask for input  *
`prefix` `xs`         | execute one command for each image *           | ask for input  *
`prefix` `xg`         | execute one command for all images *           | ask for input  *

When the user wants to execute a custom command it is useful to be able to refer to the filenames
of the images that have been selected with the `prefix`. In order to do that it is possible to
make use of the following placeholders.

For the `xs` and `xi` actions:<br>
- `%s` is replaced with the original file
- `%e` is replaced with the edited file (see [User Defined Scripts]())

For the `xg` action:<br>
- `%S` is replaced by all the files side by side
- `%E` is replaced by all the edited files side by side

### Command Mode
Much like vim the user is able to perform the actions of the `Normal` mode in a `Command` mode
which can be initiated by pressing `:`. A `Command` mode command has the following structure
```
:(prefix) command [arguments]
```
The `prefix` can be automatically placed on the command line if the user types the desired indices
before typing `:`. In any case the user can type `(` `prefix` `)` and achieve the same effect.
Modifications of the `prefix` are of course possible by simply erasing and rewriting the `prefix`
part.

The `command` is a keyword describing the desired action. The `argument` is used in commands that currently support arguments. The supported commands with their optional arguments along
with their corresponding `Normal` mode keybindings are
Command [Argument] | Keybinding
:-:|:-:
toggle [names, prompt, reverse] | `tn`, `tp`, `tr`
batch [next, last, previous, first] | `n or →`, `N or Shift + →`, `p or ←`, `P or Shift + ←`
scaler [crop, distort, fit_contain, contain, forced_cover, cover] | `su`
sort [name, time, size, extension] | `ss`
quit | `q`
setgrid | `sg`
rename | `ci`
delete | `di`
tag | `ti`
untag | `dt`
goto | `gi`
undo | `u`
redo | `Ctrl + r`
write | `wi`
rotateright | `r`
rotateleft | `R`
! | `xs`
!% | `xg`

If the user presses `Enter` without providing a valid `prefix` then the program will ask for one,
like it does in `Normal` mode.

### Additional Information

#### Autocomplete
When the user is required to type some input then basic autocomplete is provided. By pressing
`Tab` and `Shift + Tab` the user can iterate over the suggestions for the current action.

#### Command Mode History
The intuitive action of pressing the `Up` and `Down` arrows to iterate over the command history
works as expected. This feauture is a little "smart", in the sense that it only shows commands
that have the same prefix as the currently typed input. 
