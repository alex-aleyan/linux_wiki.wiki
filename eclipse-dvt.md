### Useful VIM Commands (^ means while holding CTRL key):

1. Download the distro: [dvt-eclipse](https://www.dvteclipse.com/download)

1. Move the cursor:

    ```
    vi file.txt +/foo  to move the cursor to the first instance of the foo string in file
    h, j, k, l         left, down, up, right 
    w, e, b            forward 1 word, forward to the next end of word, back 1 word
    H, M, L            Move to Highest, Middle, Lowest line on the screen
    ), }               Move forward one sentence, move forward one paragraph
    u, ^R              undo, redo
    G                  Go to the last line
    o, O               Start new line below, start new line above
    ~                  Toggle the case of the character under the cursor
    5G 3G $G           Go to line 5, 3, last line
    2| 11|             Go to column 2, 11 in the current line
    0, $               moves the cursor to the beginning/end of the line
    ```

1. Screen Manipulations:

    ```
    ^f	move forward one screen
    ^b	move backward one screen
    ^d	move down (forward) one half screen
    ^u	move up (back) one half screen
    ^l	redraws the screen
    ^r	redraws the screen, removing deleted lines
    ```