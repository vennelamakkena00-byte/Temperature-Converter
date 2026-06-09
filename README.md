# Weight Converter

A simple command-line program written in C that converts weight between **kilograms and pounds**.

Presenter: Makkena Vennela

---

## Project Structure

```
├── main.c        # Source code
├── main.exe      # Compiled executable (Windows)
└── README.md     # Project documentation
```

## Features

- Convert **Kilograms → Pounds**
- Convert **Pounds → Kilograms**
- Results displayed with 2 decimal precision

## How to Compile & Run

**Compile:**
```bash
gcc main.c -o main
```

**Run (Windows):**
```bash
main.exe
```

**Run (Linux/Mac):**
```bash
./main
```

## Usage

```
Weight Conversion Calculator
1. Kilograms to Pounds
2. Pounds to Kilograms
Enter your choice (1 or 2):
```

Enter `1` or `2`, then input the weight value when prompted.

### Example

```
Enter your choice (1 or 2): 1
Enter the weight in kilograms: 70
70.00 kilograms is equal to 154.32 pounds
```

## Conversion Formula

| Direction            | Formula                        |
|----------------------|--------------------------------|
| Kilograms → Pounds   | `pounds = kg × 2.20462`        |
| Pounds → Kilograms   | `kg = pounds ÷ 2.20462`        |

## Language & Requirements

- **Language:** C
- **Compiler:** GCC (or any standard C compiler)
- **Dependencies:** None (uses only `stdio.h`)
