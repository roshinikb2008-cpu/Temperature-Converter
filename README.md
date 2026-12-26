# Temperature Converter in C

A menu-driven C program that converts temperatures between Celsius and Fahrenheit using conditional statements and a `do-while` loop.

## Features

- Convert Celsius to Fahrenheit.
- Convert Fahrenheit to Celsius.
- Display results to two decimal places.
- Repeat the menu until the user selects **Exit**.
- Display an error message for an invalid menu choice.

## Conversion formulas

- **Celsius to Fahrenheit:** `F = (C × 9/5) + 32`
- **Fahrenheit to Celsius:** `C = (F − 32) × 5/9`

## Requirements

- A C compiler such as GCC (or another standard C compiler).
- Windows, Linux, or macOS.

## Compile and run

### Linux / macOS

```bash
gcc temperature_converter.c -o temperature_converter
./temperature_converter
```

### Windows (MinGW GCC)

```bash
gcc temperature_converter.c -o temperature_converter.exe
temperature_converter.exe
```

## Sample run

```text
===== TEMPERATURE CONVERTER =====
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
3. Exit
Enter your choice: 1
Enter temperature in Celsius: 25
Temperature in Fahrenheit: 77.00 F

===== TEMPERATURE CONVERTER =====
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
3. Exit
Enter your choice: 2
Enter temperature in Fahrenheit: 98.6
Temperature in Celsius: 37.00 C

===== TEMPERATURE CONVERTER =====
1. Celsius to Fahrenheit
2. Fahrenheit to Celsius
3. Exit
Enter your choice: 3
Thank you. Program ended.
```

## Concepts used

- Variables and `float` data type
- `printf()` and `scanf()` for input/output
- Arithmetic operators
- `if-else if-else` conditional statements
- `do-while` loop

## Project scope

This program performs the two standard temperature conversions only. It accepts numeric input and does not store conversion history or support other temperature scales.

## Reference

Prepared with reference to the uploaded mini-project report, **Temperature Converter – Celsius to Fahrenheit and Fahrenheit to Celsius using conditional statements** (26GE005 – Problem Solving Using C).
