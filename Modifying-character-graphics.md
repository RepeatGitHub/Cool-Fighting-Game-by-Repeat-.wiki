So, you want to change existing graphics (for characters). Well, that's probably the easiest and clearest thing to do in a mod.

### Step 1: Navigate to your fork's module.js file.
Self-explanatory.

### Step 2: Find the file you want to modify.
Most of the file is just a line that starts with the message `"myImages[#][#][#]=["` and ends with the message `"];"`. These are how images are stored for Cool Fighting Game for the most part. The first number is the character number. The second is what the frame1 variable calls. 
- [0] is the idle animation (4 frames)
- [1] is the walking animation (4 frames)
- [2] is the ducking animation (1 frame)
- [3] is the jumping animation (2 frames)
- [4] is the neutral attack animation (2 frames)
- [5] is the "ouch" animation (1 frame)
- [6] is the up special animation (2 frames)
- [7] is the charge attack animation (depending on character, 4-9, but most characters have 4)
- [8] is the down special animation (2 frames)
- [9] is the aerial down special animation (not implemented yet)
- and [69] is the character selection screen image. (1 frame)

### Step 3: Modify away!
Since colors are stored in variables (with a transparent pixel being called 'x'), you can try to create with the limits of the colors bl (black), wh (white), rd (red), bu (blue), wn (near-white, used for when you want the color to not change for alternate costumes such as Nidorino's teeth), g.a-g.f (white color palette that works for a gradient), tbl (semi-transparent black), and twh (semi-transparent white), or you can go to the top of module.js (where the variables are defined as "var bl = color(0,0,0);") and add your own colors in RGB to use.

### Step 4: See your changes
If you're using Replit, you can navigate to the Webview window and press the Run button. Try to play the game. If it freezes, you probably made a syntax error somewhere. Otherwise, nice!

### Step 5: Save your changes
If you're unfamiliar with Replit, you need to make a commit to save your changes back to Github. Be sure to open the Git tab, label your commit, and save it! (If you're on normal Github, it automatically makes a commit every time you save changes.)