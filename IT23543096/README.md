# Assignment 1 – Transliteration Accuracy Testing
**IT3040 – ITPM | BSc (Hons) in Information Technology – Year 3**

This project automates testing of the Chat Sinhala transliteration function at  
[https://www.pixelssuite.com/chat-translator](https://www.pixelssuite.com/chat-translator)  
using **Playwright** and **Python**.

---

## Prerequisites

- Python 3.11 or 3.12
- Google Chrome (recommended) or Chromium (installed automatically by Playwright)
- pip (Python package manager)

---

## Folder Structure

```
IT23543096/
├── test_automation/
│   ├── test_automation.py          # Main Playwright automation script
│   └── IT23543096.xlsx  # Test cases Excel file
└── README.md
```

---

## Installation (One-Time Setup)

Open **Command Prompt** (Windows) or **Terminal** (macOS/Linux) and navigate to the project folder:

```bash
cd /d D:\test_automation
```

Then run the following commands to install dependencies:

```bash
pip install -U pip
pip install playwright openpyxl
playwright install
```

---

## Running the Tests

From the `test_automation` root directory, run:

```bash
python test_automation.py --excel "IT23543096.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 10000 --type-delay-ms 100 --slow-mo-ms 500 --save-every 1 --keep-open               
```

### Command-Line Arguments

| Argument | Description | Default |
|---|---|---|
| `--excel` | Path to the Excel test cases file | Auto-detected |
| `--url` | URL of the application under test | `https://www.pixelssuite.com/chat-translator` |
| `--wait-ms` | Milliseconds to wait for output after input | `10000` |
| `--type-delay-ms` | Delay between keystrokes (ms) | `100` |
| `--slow-mo-ms` | Playwright slow-motion delay (ms) | `500` |
| `--save-every` | Save Excel every N rows | `1` |
| `--keep-open` | Keep browser open after tests finish | `false` |
| `--headless` | Run browser in headless mode (no UI) | `false` |

---

## Checking Results

After the script completes:

1. Open `test_automation/IT23543096.xlsx`
2. Review the **Actual output** column (E) – automatically filled by Playwright
3. Review the **Status** column (F) – shows `PASS` or `FAIL`

---

## Test Case Coverage

The Excel file contains **50 negative test cases** covering all **24 Singlish input types** defined in Appendix 1:

| # | Singlish Input Type | Test Cases |
|---|---|---|
| 1 | Question forms | Neg_0001, Neg_0002, Neg_0049 |
| 2 | Command forms | Neg_0003, Neg_0004 |
| 3 | Greetings | Neg_0005, Neg_0006 |
| 4 | Requests | Neg_0007, Neg_0008 |
| 5 | Responses | Neg_0009, Neg_0010 |
| 6 | Repeated Words | Neg_0011, Neg_0012 |
| 7 | Inputs with Punctuation Marks | Neg_0013, Neg_0014 |
| 8 | Romanization / Spelling Variants | Neg_0015, Neg_0016 |
| 9 | Isolated English Word Insertions | Neg_0017, Neg_0018 |
| 10 | Multi-Word English Phrases | Neg_0019, Neg_0020 |
| 11 | English Digital Terms | Neg_0021, Neg_0022 |
| 12 | Platform/App Names | Neg_0023, Neg_0024 |
| 13 | English Abbreviations/Acronyms | Neg_0025, Neg_0026 |
| 14 | English Clipped Forms | Neg_0027, Neg_0028 |
| 15 | Place Names Embedded | Neg_0029, Neg_0030 |
| 16 | Person Names Embedded | Neg_0031, Neg_0032 |
| 17 | Numbers and Numeric Suffixes | Neg_0033, Neg_0034 |
| 18 | Inputs with Currency | Neg_0035, Neg_0036 |
| 19 | Inputs with Time Formats | Neg_0037, Neg_0038 |
| 20 | Inputs with Dates | Neg_0039, Neg_0040 |
| 21 | Inputs with Unit of Measurements | Neg_0041, Neg_0042 |
| 22 | Inputs with Slang and Casual Phrasing | Neg_0043, Neg_0044, Neg_0050 |
| 23 | Online Identifiers in Singlish | Neg_0045, Neg_0046 |
| 24 | Inputs Containing Emojis | Neg_0047, Neg_0048 |

> **Note:** All 50 test cases are **negative** (TC IDs begin with `Neg_`) because the assignment requires identifying scenarios where the system **fails** to correctly convert Singlish to Sinhala.

---

## Notes

- Do **not** manually edit the **Actual output** or **Status** columns — these are filled automatically by the script.
- Input length types: **S** (≤ 30 characters), **M** (31–299 characters), **L** (300–450 characters).
- The application being tested is the **Chat Sinhala** transliteration mode only. Standard Sinhala mode is out of scope.
