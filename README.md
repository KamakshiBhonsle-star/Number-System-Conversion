# Number System Converter

A menu-driven C program that converts numbers between the Decimal,
Binary, Octal, and Hexadecimal number systems.

## Features

The program supports these 12 conversions:

  From          To
  ------------- -------------
  Decimal       Binary
  Decimal       Octal
  Decimal       Hexadecimal
  Binary        Decimal
  Binary        Octal
  Binary        Hexadecimal
  Octal         Decimal
  Octal         Binary
  Octal         Hexadecimal
  Hexadecimal   Decimal
  Hexadecimal   Binary
  Hexadecimal   Octal

## Technologies Used

-   C Programming Language
-   Standard C libraries: `stdio.h`, `string.h`, and `math.h`
-   `conio.h` for keyboard input using `getch()`

## How to Run

1.  Open `Number_System_Conversion.c` in a C compiler that supports the
    functions used in this program.
2.  Compile the source file.
3.  Run the compiled program.
4.  Choose a conversion from the menu.
5.  Enter the number when prompted.
6.  Follow the on-screen options to continue, return to the main menu,
    or exit.

## Menu Options

-   Enter `1` to `9` for the listed Decimal, Binary, and Octal
    conversions.
-   Enter `A` for Hexadecimal to Decimal.
-   Enter `B` for Hexadecimal to Binary.
-   Enter `C` for Hexadecimal to Octal.
-   Enter `E` to exit.

After a conversion, use the displayed options to repeat the same
conversion, return to the main menu, or exit.

## Notes

-   This source uses legacy console functions such as `getch()`,
    `clrscr`-style screen handling through `system("cls")`, and string
    functions such as `strrev()` and `strupr()`. It is intended for a
    compatible compiler/environment (for example, older Turbo C-style
    setups).
-   The program does not include comprehensive input validation. Enter
    numbers using valid digits for the selected number system.
-   The source uses integer variables, so very large values may exceed
    the supported range.

## Project File

-   `Number_System_Conversion.c` --- source code for the converter.

## Author

Created as a C programming project for learning number-system
conversions.
