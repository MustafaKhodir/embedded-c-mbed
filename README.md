# Embedded C and C++: mbed Guessing Game and Keyword Counter

Two programs. The first is a guessing game in C++ that runs on an ARM mbed board and talks to a C program on the PC over a serial link, with the keypad, LCD and LED bar on the board all used in the game. The second is a command line tool in C that scans a large text file and counts how many times each word from a keyword list appears, using a linked list so everything is matched in one pass.

![The mbed board during a game. The LCD shows the game has begun with seven guesses left, and the LED bar is lit to show the game is live](media/board-game-begins.jpg)

## What it does

### Guessing game

- The player sets a secret number between 1 and 30 on the board's keypad. A second digit confirms it, and so does a single 4 to 9, since nothing from 40 up is in range. Anything outside the range gets "# not in range" on the LCD and they try again.
- The LED bar comes on to show the game is live, and the board prints Game_Begins down the serial link so the PC program knows to start.
- A second player on the PC types guesses. Each one goes to the board over UART at 9600 baud, and the board answers "too high", "too low" or "Your score is N", where N is how many guesses it took.
- There are seven guesses. During the game the LCD shows "Game begins" on the top row and the guesses left on the bottom row.
- When the game ends the LEDs flash, the LCD shows the score with "Well Done :)" or the game over message, and then "BYE" and "BYE:)". Press reset on the board to play again.

### Keyword counter

- Asks for two file names: a keyword list (one word per line) and the text to search. Press Enter to use the default sample files.
- Counts whole word matches only, so "prison" does not match inside "imprisoned".
- Prints a table sorted by count, highest first, and writes the same table to Results.txt, along with how long the search took.

On the sample text, which is a 361 KB file of film reviews, the twelve keywords are counted in about 0.05 seconds.

## My role

Both programs are solo work. I designed the game flow and the flowchart, wrote the board code and the PC code, wired up the game to the keypad, LCD and LED bar, and tested it on the real board. The board photos come from an earlier version that accepted 0 to 30. The final 1 to 30 version is shown running in the PC simulation in the demo. For the keyword counter I chose the linked list design and the one pass matching approach and wrote all the code.

## How it works

### Guessing game, board side

The board program, outlined in `outline/guessing_game/mbed_game.cpp`, was written in the Keil online compiler with the mbed and TextLCD libraries.

The keypad has 16 keys in 4 rows and 4 columns. The code picks a column by writing its number, 0 to 3, as a binary value on the three column select lines, then checks the four row lines, so three lines are enough to scan all four columns. A lookup table turns the row and column into the character printed on the key. Writing a 16 bit pattern to the shift register lights the LED bar.

| Part | Signal | mbed pin |
| --- | --- | --- |
| 4 by 4 keypad | Column select, column number 0 to 3 in binary | p26, p25, p24 |
| 4 by 4 keypad | Row inputs | p14, p13, p12, p11 |
| 16 by 2 LCD | RS | p15 |
| 16 by 2 LCD | E | p16 |
| 16 by 2 LCD | D4 to D7 | p17, p18, p19, p20 |
| LED bar shift register | SPI MOSI, MISO, SCLK | p5, p6, p7 |
| LED bar shift register | Chip select | p8 |
| PC serial link | TX, RX | USBTX, USBRX |

The serial port to the PC is the board's USB link. The board reads a whole line, checks it really is a number and that it is in range, then compares it with the secret and sends the hint back.

```mermaid
flowchart TD
    A([Start]) --> B[LCD: Welcome, press a key]
    B --> C[LED bar on]
    C --> D[Enter secret number on the keypad<br/>one or two digits, C or a second<br/>digit confirms, 4 to 9 confirm at once]
    D --> E{Secret less than 1<br/>OR more than 30?}
    E -- yes --> F[LCD: # not in range, try again]
    F --> D
    E -- no --> G[Send Game_Begins to the PC<br/>guesses = 0]
    G --> H{guesses less than 7?}
    H -- no --> M[Send: Game over, secret was N<br/>LCD: Game over]
    H -- yes --> I[Read a guess from the PC]
    I --> J{Is it a number from 1 to 30?}
    J -- no --> I
    J -- yes --> K[guesses = guesses + 1]
    K --> L{Guess compared with secret}
    L -- higher --> L1[Send: Guess is too high] --> H
    L -- lower --> L2[Send: Guess is too low] --> H
    L -- equal --> N[Send: Your score is N<br/>LCD: Well Done]
    M --> O[Blink LEDs 3 times]
    N --> O
    O --> P[LCD: BYE, LED bar off]
    P --> Q([Wait for reset])
```

### Serial messages

An example exchange, using the exact strings in the board code and the PC program. The board sends "Game_Begins" and then "Enter your guess:". The PC sends 20 and the board answers "Guess is too high." After 12 it answers "Guess is too low.", and after 16, the secret number, it answers "Your score is 3."

If the PC sends something that is not a clean number, including a number with extra characters after it like 12abc, the board answers "That is not a number, try again.", and a number outside 1 to 30 gets "Number not in range (1 to 30), try again." Neither counts as a guess.

### Guessing game, PC side

The PC program, outlined in `outline/guessing_game/pc_host.c`, opens the serial port using the rs232 library, waits for the Game_Begins line, then loops: ask for a guess, send it, print the board's answer. Serial text can arrive in pieces, so it collects each reply until the board has finished it before acting on it. It stops when it sees "Your score is" or "Game over".

### Keyword counter

The keyword counter, outlined in `outline/task_handler/task_handler.c`, keeps the keywords in a doubly linked list. Each node holds the word, a count, and an index that records how much of the word has been matched so far. The search reads the big file one character at a time and feeds every character to every keyword's matcher, so the file is only read once no matter how many keywords there are. A match only counts when the character before the word and the character after it are not letters. At the end the list is sorted by count by repeatedly pulling out the node with the biggest count.

## Source code

The source code is private. Selected parts are available to employers for technical review. Contact me at [mkhodir77@gmail.com](mailto:mkhodir77@gmail.com).

## What's in this repo

- `outline/`: outline files for the main programs: function names, structure and comments only. The working logic is in the private repository.
- `media/`: photos of the board at each stage of the game and an overview of the screens.
- `media/demo/`: the demo recordings, GIFs to watch here and one MP4 with captions.

## Demo

**Keyword counter.** A real run on the sample files: 12 keywords counted across a 361 KB text file in about 0.05 seconds.

![Keyword counter run in the terminal](media/demo/keyword-counter.gif)

**Guessing game, run on a PC (simulation).** mbed_game.cpp compiled for a PC with the game logic unchanged. The keypad is read from the keyboard, and the LCD, LED bar and serial link are drawn from what the code writes to them.

![Simulated LCD, LED bar and keypad next to the serial terminal](media/demo/guessing-game-pc.gif)

Both with captions:

https://github.com/user-attachments/assets/423c9a17-01c9-4880-8fcf-d60c0b698775

The same video is in the repo as [embedded-c-demo.mp4](media/demo/embedded-c-demo.mp4) (50 s).

The full project report is available on request.

Copyright 2026 Mustafa Khodir. All rights reserved. Photos, videos and designs may not be reused without permission.
