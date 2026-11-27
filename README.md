A simple standard calculator that behaves like a pocket or Windows calculator.
Pure Python, standard library only (Python 3.8+).
Run
    python gui.py                 # calculator window (Tkinter)
    python cli.py                 # command line
    python cli.py "12 + 5"        # one calculation and exit
    python -m unittest -v         # run the tests

(Linux only: if `gui.py` says Tkinter is missing, run `sudo apt install python3-tk`.)
Keys
Key	Action
`+ − × ÷`	Operators. Chains run left to right: `2 + 3 × 4 =` gives 20
`=`	Result. Press again to repeat the last operation (`2 + 3 = =` gives 8)
`%`	After `+`/`-`: percent of the first number (`200 + 10 %` = 220). Otherwise divides by 100
`√x`  `x²`  `1/x`	Square root, square, reciprocal
`±`	Change sign
`⌫`  `CE`  `C`	Backspace, clear current number, clear everything
`MC MR M+ M−`	Memory (an `M` shows on screen when memory is not empty)
Keyboard works too: digits, `+ - * /`, `.`, `%`, Enter or `=`, Backspace,
Delete (CE) and Esc (C).
Command line examples: `12 + 5`, `7.5*4`, `ans * 2`, `sqrt 144`, `square 12`,
`inv 8`, `20% of 150`, plus `history`, `help`, `quit`.
Files
    calculator.py       calculator logic (state machine + maths, no GUI)
    gui.py              Tkinter window
    cli.py              command line version
    test_calculator.py  unit tests

Design notes
Uses `decimal.Decimal`, not `float`, so `0.1 + 0.2` is exactly `0.3`.
Results are rounded to 16 significant digits; huge or tiny results switch to
scientific notation.
The logic knows nothing about the screen, so the GUI and CLI share it, and
every key press can be unit tested without opening a window.
Errors (divide by zero, square root of a negative, overflow) appear on the
display and clear when you press a digit or C.
