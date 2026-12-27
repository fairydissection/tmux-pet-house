<div align="center">

# 🏡 tmux Pet House

**A tiny cottage for the corner of your terminal.**

Your build has 47 seconds left. Plenty of time to feed a bunny.

~~~text
         ✧                  ☾                 ✧
        /\                 /\                /\
       /  \               /  \              /  \
      /____\             /____\            /____\
     │U•ᴥ•U │           │^•ω•^ │          │ᕱ•ᴗ•ᕱ │
     ╰──────╯           ╰──────╯          ╰──────╯
       Pip                Miso               Bun
~~~

**tmux** · **Python 3** · **zero pip installs**

[Move in](#move-in) · [House keys](#house-keys) · [Cottage upkeep](#cottage-upkeep)

</div>

## Meet the neighbors

| 🍯 Pip · Honey Cottage | 🪻 Miso · Lilac Cottage | 🍓 Bun · Berry Cottage |
| :---: | :---: | :---: |
| Puppy. Greets every commit like you’ve been gone for a year. | Kitty. Has reviewed your code and will sleep on it. | Bunny. Heard you had a stash. Assumed it was carrots. |

## Move in

> **Coming soon** · The plugin files are still moving in. These instructions will work once `pet-house.tmux`, `house.py` and `sprites.py` are here.

You’ll need **tmux 3.5+**, **Python 3.9+** with curses, and a UTF-8 color terminal. Leave room for a 32-column side pane at least 13 rows tall. Pet House runs independently of Mozzi OS.

Add this line to `~/.tmux.conf` before TPM starts.

~~~tmux
set -g @plugin 'fairydissection/tmux-pet-house'
~~~

Reload your config, then press **prefix → Shift+I** to install. Press **prefix → Shift+P** to open the cottage. The default tmux prefix is **Ctrl+B**.

<details>
<summary>Moving in without TPM?</summary>

~~~sh
git clone https://github.com/fairydissection/tmux-pet-house.git ~/tmux-pet-house
~~~

Add this line to `~/.tmux.conf` and reload it.

~~~tmux
run-shell 'sh ~/tmux-pet-house/pet-house.tmux'
~~~

</details>

## House keys

Focus the cottage and press a key, or click a button with tmux mouse mode enabled.

| Key | What happens |
| :---: | --- |
| **H** | Go exploring inside the pane or call your pet home. |
| **F** | Come home for a snack. Look for *nom nom*. |
| **P** | Give a little love. |
| **S** | Switch pets. Pip → Miso → Bun → Pip. |
| **X** | Lights out. Press again to show a pet. |
| **Q** | Close the cottage. |

**♥ ♥ ♥ ♡ ♡** · Each pet has its own five-minute snack meter. One heart fades each minute. The tmux server remembers your last **S** selection, but closing the pane clears the snack meters.

## Cottage upkeep

Already using **prefix → Shift+P**? Put `set -g @pet-house-key 'M-p'` before the plugin loads to use **prefix → Alt+P** instead.

If TPM skips the launcher, run `chmod +x ~/.tmux/plugins/tmux-pet-house/pet-house.tmux` and reload tmux.

<div align="center">

✦  Made by <a href="https://github.com/fairydissection">fairydissection</a>  ·  Please close the gate. Bun is very fast.  ✦

</div>
