# CIN and LLPIN Checker

Paste a list of Indian company numbers and see what each one means.

[Live demo](https://Kesigaabj20.github.io/CIN-checker/)

## About the project

A single web page that checks the format of CINs and LLPINs and explains them in plain language. It is meant for CAs, lawyers and business owners. Checking happens in your browser, so pasted numbers are not uploaded.

## Objectives

- Check many numbers at once, one per line.
- Say exactly what is wrong with an invalid number.
- Work comfortably on both a phone and a laptop.

## Features

| Feature | What it does |
| --- | --- |
| Validation | Marks each number valid or not valid, with reasons |
| Breakdown | Splits a CIN into labelled parts |
| Duplicates | Points out repeated numbers |
| Filters | All, Valid, Not valid |
| CSV export | Downloads the results |
| Themes | Light and dark toggle |

## How a CIN is read

```text
L       17110      MH      1973    PLC     019786
│       │          │       │       │       └─ Registration number
│       │          │       │       └───────── Company type
│       │          │       └───────────────── Year of incorporation
│       │          └───────────────────────── State
│       └──────────────────────────────────── Industry code
└──────────────────────────────────────────── Listed (L) or unlisted (U)
```

An LLPIN looks like `AAA-1234` and does not contain a state or year.

## Technologies used

HTML, CSS and JavaScript, with Google Fonts (Geist). No framework and no build step.

## Project structure

```text
.
├── index.html    # The whole app: layout, styles and checking logic
├── README.md     # This file
└── ai-chats/     # Exported AI conversations
```

## How to run

1. Download or clone this repository.
2. Open `index.html` in any modern browser.

There is nothing to install.

## Results

The checking logic was run on these sample inputs:

| Input | Result |
| --- | --- |
| `L17110MH1973PLC019786` | Valid: listed public company, Maharashtra, 1973 |
| `AAA-1234` | Valid: LLP |
| `U72200KA2015PTC08251` | Not valid: 20 characters instead of 21 |
| `X72900KA2020PTC134567` | Not valid: first character must be L or U |

## Limitations

- A valid result means the format is correct, not that the company or LLP exists.
- The industry code is checked for five digits only.
- Company type meanings come from secondary guides, not an official MCA specification. Sources differ on `FLC`, `GAP` and `GAT`.
- State codes and the LLPIN format still need checking against MCA records.
- Foreign company registration numbers (FCRN) are not supported.

## Author

Kesigaa B J
