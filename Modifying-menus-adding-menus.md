Adding menus is simpler, but can be a bit harder since it requires knowledge of normal Processing Javascript and creation of shapes via it.

### Step 1: Find the area you want to edit
Go to script.js. Then, using Ctrl+F (or Cmd+F if you're a Mac user like the uncool dude I am), look for "`mode===`". There are a few menu options, but the names are pretty self-explanatory.

### Step 2a: (If modifying menus) Edit.
I uh... don't know how to explain, but pretty much every menu other than "`mode===play`" has easily editable graphics that are hard-coded.

### Step 2b: (If adding menus) Add.
Pretty much, if you're using Replit and go to the top of `var draw = function() {` and press the triangles to the left of the code after that line all the way down, you can notice where the last `if (mode==="something") {` is. If you're not using Replit, you have to find it manually. In either case, at that point, you can place a new mode line along the lines of `if (mode==="exampleMode") {}`. Then, just place your code in there. (And be sure you edit the `var mode = exampleMode;` to whatever mode you are editing so you can playtest it!)

### Step 3: Save.
Explained in the [Modifying character graphics](https://github.com/RepeatGitHub/Cool-Fighting-Game-by-Repeat-/wiki/Modifying-character-graphics) page on Step 5. This will be assumed that you know how to save from here on.