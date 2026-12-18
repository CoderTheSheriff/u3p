# Ultimate 3x3 Protocol, Version 1.0.0

U3P is a line-based text protocol between a GUI and an Ultimate Tic-Tac-Toe engine. Examples use output from [**QuantumOX 0.1.0**](https://github.com/official-quantumox/QuantumOX/).

## Table of Contents

- [1. Introduction](#1-introduction)
  - [1.1 Notation in This Document](#11-notation-in-this-document)
- [2. Move Representation](#2-move-representation)
  - [2.1 Board Layout](#21-board-layout)
  - [2.2 Dimensions and Layers](#22-dimensions-and-layers)
  - [2.3 Index Conversion](#23-index-conversion)
  - [2.4 The Null Move](#24-the-null-move)
  - [2.5 Game Rules (3×3)](#25-game-rules-33)
- [3. UTTTN Notation](#3-utttn-notation)
  - [3.1 Fields](#31-fields)
  - [3.2 Board State](#32-board-state)
  - [3.3 Active Player](#33-active-player)
  - [3.4 Target Miniboard](#34-target-miniboard)
  - [3.5 Fullmove Number](#35-fullmove-number)
  - [3.6 Examples](#36-examples)
  - [3.7 Higher Dimensions](#37-higher-dimensions)
- [4. Summaries](#4-summaries)
  - [4.1 Command Summary](#41-command-summary)
  - [4.2 Error Summary](#42-error-summary)
- [5. Commands](#5-commands)
  - [5.1 `hello` / `hi`](#51-hello--hi)
  - [5.2 `listopt`](#52-listopt)
  - [5.3 `newgame`](#53-newgame)
  - [5.4 `about`](#54-about)
  - [5.5 `getopt`](#55-getopt)
  - [5.6 `conf`](#56-conf)
  - [5.7 `startplay`](#57-startplay)
  - [5.8 `srch`](#58-srch)
  - [5.9 `halt`](#59-halt)
  - [5.10 `undo`](#510-undo)
  - [5.11 `draw`](#511-draw)
  - [5.12 `show`](#512-show)
  - [5.13 `eval`](#513-eval)
  - [5.14 `bench`](#514-bench)
  - [5.15 `resign`](#515-resign)
  - [5.16 `bye` / `quit` / `exit`](#516-bye--quit--exit)
- [Appendix A. Example Full Session](#appendix-a-example-full-session)

---

## 1. Introduction

### 1.1 Notation in This Document

| Prefix | Meaning |
| :----: | :------ |
| `>>` | A command the GUI or the user sends |
| `<<` | A reply or trace the engine sends |

> [!IMPORTANT]
> These prefixes are notation only. They are not sent between the GUI and the engine.

---

## 2. Move Representation

Moves are **1-based flat cell indices** in `1 ... total_cells`. A cell is a single square on the board.

### 2.1 Board Layout

To visualize:

```
 +----+----+----+ +----+----+----+ +----+----+----+
 | 1  | 2  | 3  | | 4  | 5  | 6  | | 7  | 8  | 9  |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 10 | 11 | 12 | | 13 | 14 | 15 | | 16 | 17 | 18 |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 19 | 20 | 21 | | 22 | 23 | 24 | | 25 | 26 | 27 |
 +----+----+----+ +----+----+----+ +----+----+----+
 +----+----+----+ +----+----+----+ +----+----+----+
 | 28 | 29 | 30 | | 31 | 32 | 33 | | 34 | 35 | 36 |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 37 | 38 | 39 | | 40 | 41 | 42 | | 43 | 44 | 45 |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 46 | 47 | 48 | | 49 | 50 | 51 | | 52 | 53 | 54 |
 +----+----+----+ +----+----+----+ +----+----+----+
 +----+----+----+ +----+----+----+ +----+----+----+
 | 55 | 56 | 57 | | 58 | 59 | 60 | | 61 | 62 | 63 |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 64 | 65 | 66 | | 67 | 68 | 69 | | 70 | 71 | 72 |
 +----+----+----+ +----+----+----+ +----+----+----+
 | 73 | 74 | 75 | | 76 | 77 | 78 | | 79 | 80 | 81 |
 +----+----+----+ +----+----+----+ +----+----+----+
```

Indexing is row-wise across the whole board, not miniboard by miniboard. The same rule applies to larger grids.

<details>
<summary>4×4 board layout</summary>

```
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 1   | 2   | 3   | 4   | | 5   | 6   | 7   | 8   | | 9   | 10  | 11  | 12  | | 13  | 14  | 15  | 16  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 17  | 18  | 19  | 20  | | 21  | 22  | 23  | 24  | | 25  | 26  | 27  | 28  | | 29  | 30  | 31  | 32  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 33  | 34  | 35  | 36  | | 37  | 38  | 39  | 40  | | 41  | 42  | 43  | 44  | | 45  | 46  | 47  | 48  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 49  | 50  | 51  | 52  | | 53  | 54  | 55  | 56  | | 57  | 58  | 59  | 60  | | 61  | 62  | 63  | 64  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 65  | 66  | 67  | 68  | | 69  | 70  | 71  | 72  | | 73  | 74  | 75  | 76  | | 77  | 78  | 79  | 80  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 81  | 82  | 83  | 84  | | 85  | 86  | 87  | 88  | | 89  | 90  | 91  | 92  | | 93  | 94  | 95  | 96  |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 97  | 98  | 99  | 100 | | 101 | 102 | 103 | 104 | | 105 | 106 | 107 | 108 | | 109 | 110 | 111 | 112 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 113 | 114 | 115 | 116 | | 117 | 118 | 119 | 120 | | 121 | 122 | 123 | 124 | | 125 | 126 | 127 | 128 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 129 | 130 | 131 | 132 | | 133 | 134 | 135 | 136 | | 137 | 138 | 139 | 140 | | 141 | 142 | 143 | 144 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 145 | 146 | 147 | 148 | | 149 | 150 | 151 | 152 | | 153 | 154 | 155 | 156 | | 157 | 158 | 159 | 160 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 161 | 162 | 163 | 164 | | 165 | 166 | 167 | 168 | | 169 | 170 | 171 | 172 | | 173 | 174 | 175 | 176 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 177 | 178 | 179 | 180 | | 181 | 182 | 183 | 184 | | 185 | 186 | 187 | 188 | | 189 | 190 | 191 | 192 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 193 | 194 | 195 | 196 | | 197 | 198 | 199 | 200 | | 201 | 202 | 203 | 204 | | 205 | 206 | 207 | 208 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 209 | 210 | 211 | 212 | | 213 | 214 | 215 | 216 | | 217 | 218 | 219 | 220 | | 221 | 222 | 223 | 224 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 225 | 226 | 227 | 228 | | 229 | 230 | 231 | 232 | | 233 | 234 | 235 | 236 | | 237 | 238 | 239 | 240 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
 | 241 | 242 | 243 | 244 | | 245 | 246 | 247 | 248 | | 249 | 250 | 251 | 252 | | 253 | 254 | 255 | 256 |
 +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+ +-----+-----+-----+-----+
```

</details>

### 2.2 Dimensions and Layers

For a board of size `N` with `D` dimensions:

| Quantity | Definition |
| :------- | :--------- |
| `total_cells` | `N^(D + 2)`, where `D ≥ 2` |
| `LC` (cells in each layer) | `N^4` |
| `L` (number of layers) | `total_cells / LC` |

Layers are numbered `1 ... L`.

### 2.3 Index Conversion

Indices run left to right, then top to bottom, across the whole layer, as shown in [2.1](#21-board-layout). `row` and `col` below are 0-based positions within a layer. `macro` (the miniboard) and `cell` are 1-based. In these formulas, `cell` is the square's position inside its miniboard.

Flat index `i` to position:

```text
layer = floor((i − 1) / LC) + 1
r     = (i − 1) mod LC
row   = floor(r / N²)
col   = r mod N²
macro = floor(row / N) × N + floor(col / N) + 1
cell  = (row mod N) × N + (col mod N) + 1
```

Position to flat index:

```text
row = floor((macro − 1) / N) × N + floor((cell − 1) / N)
col = ((macro − 1) mod N) × N + ((cell − 1) mod N)
i   = (layer − 1) × LC + row × N² + col + 1
```

| Index | Board | Layer | Macro | Cell |
| :---: | :---- | :---: | :---: | :--: |
| `4` | 3×3 | 1 | 2 | 1 |
| `41` | 3×3 (centre) | 1 | 5 | 5 |
| `17` | 4×4 | 1 | 1 | 5 |
| `122` | 3×3×3 (centre) | 2 | 5 | 5 |
| `130` | 3×3×3 | 2 | 5 | 7 |

For `N = 3`, `LC = 81`. `D = 2` gives one layer (indices `1…81`) and `D = 3` gives three (indices `1…243`).

### 2.4 The Null Move

> [!WARNING]
> `0000` means "no move" (no legal move exists). It is never a legal move index.

### 2.5 Game Rules (3×3)

- X moves first. The first move may be any cell.
- The played cell's position inside its miniboard sets the miniboard for the opponent's next move.
- A miniboard is completed when a player has three in a line on it, or when it is full. No further moves are legal there.
- A player sent to a completed miniboard may play on any open miniboard.
- Three won miniboards in a line win the game, and no further moves are legal. If no legal move remains and neither player has such a line, the game is drawn.

---

## 3. UTTTN Notation

UTTTN is a single-line string that describes the complete state of an Ultimate Tic-Tac-Toe game. An `N×N` game has a grid of `N²` rows by `N²` columns, divided into `N²` miniboards per layer.

### 3.1 Fields

A valid UTTTN string consists of four space-separated fields:

```text
<board_state> <active_player> <target_miniboard> <fullmove_number>
```

| # | Field | Values | Purpose |
| :-: | :---- | :----- | :------ |
| 1 | `<board_state>` | Rows separated by `/` | The full grid from top to bottom |
| 2 | `<active_player>` | `x`, `o` | Whose turn it is to move next |
| 3 | `<target_miniboard>` | `-` or a miniboard number | Which miniboard the active player must play in |
| 4 | `<fullmove_number>` | Starts at `1` | Counter tracking the game's progression |

### 3.2 Board State

**Board state** represents the full grid from top to bottom.

| Element | Encoding |
| :------ | :------- |
| Rows | Separated by a forward slash (`/`). There are `N²` rows per layer: 9 for 3x3, 16 for 4x4, 25 for 5x5. |
| Pieces | `X` and `O` represent player marks. |
| Empty Cells | A number gives the count of consecutive empty squares (`1` to `N²`). Each run is written as one number, and every row totals `N²` cells. |

> [!IMPORTANT]
> Read consecutive digits as one number: `16` means sixteen empty squares, not one followed by six.

### 3.3 Active Player

**Active player** indicates whose turn it is to move next.

| Value | Meaning |
| :---: | :------ |
| `x` | Player X's turn |
| `o` | Player O's turn |

> [!IMPORTANT]
> When a game is won, an asterisk follows the winner's letter (`x*` or `o*`). A drawn game has no asterisk, and the field shows the side that would have moved next. In any finished game the target miniboard is `-`.

### 3.4 Target Miniboard

**Target Miniboard** specifies the miniboard the active player must play in. Miniboards are numbered from `1`, left to right and top to bottom, continuing layer by layer.

| Board | Miniboards |
| :---- | :--------: |
| 3×3 | `1–9` |
| 4×4 | `1–16` |
| 5×5 | `1–25` |
| 3×3×3 | `1–27` (`1–9` on layer 1, `10–18` on layer 2, `19–27` on layer 3) |

| Value | Meaning |
| :---: | :------ |
| `-` (Dash) | Free move. The active player may play on any open miniboard (used at the start of the game, when sent to an already completed miniboard or when a game has already ended). |
| `<n>` | The active player must play in miniboard `n`. |

### 3.5 Fullmove Number

**Fullmove number** is a counter tracking the game's progression. It starts at `1` and increments by `1` after Player O completes a turn.

### 3.6 Examples

#### 3.6.1 Starting Position

```text
9/9/9/9/9/9/9/9/9 x - 1
```

Board:

```
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
```

| Attribute | Value |
| :-------- | :---- |
| Turn | x (Player X to move first). |
| Target | `-` (Free move anywhere on the board). |
| Move | 1 (Game has just initialized). |

#### 3.6.2 Opening Move

```text
9/9/9/9/4X4/9/9/9/9 o 5 1
```

Board:

```
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   | X |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
```

| Attribute | Value |
| :-------- | :---- |
| Turn | o (Player O to move). |
| Target | 5 (Because X played in the center cell, O is forced to play in miniboard 5). |
| Move | 1 (First full turn is in progress). |

#### 3.6.3 Mid-Game State

```text
9/3X3O1/9/4OX3/1O2X4/3X5/9/1O7/9 x - 5
```

Board:

```
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | | X |   |   | |   | O |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   | O | X | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   | O |   | |   | X |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | | X |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   | O |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
 |   |   |   | |   |   |   | |   |   |   |
 +---+---+---+ +---+---+---+ +---+---+---+
```

| Attribute | Value |
| :-------- | :---- |
| Turn | x (Player X to move). |
| Target | `-` (O's previous move directed X to a miniboard that is already won, granting X a free move anywhere). |
| Move | 5 (Currently on move 5). |

One move sequence that reaches this position is `startplay place 41 32 13 38 33 17 49 65`.

#### 3.6.4 Empty 4×4 Board

```text
16/16/16/16/16/16/16/16/16/16/16/16/16/16/16/16 x - 1
```

### 3.7 Higher Dimensions

For three or more dimensions, the layers are separated by `|`:

```
<layer1_macros>|<layer2_macros>|<layer3_macros> <active_player> <target_miniboard> <fullmove_number>
```

An empty board on 3×3×3 is:

```text
9/9/9/9/9/9/9/9/9|9/9/9/9/9/9/9/9/9|9/9/9/9/9/9/9/9/9 x - 1
```

---

## 4. Summaries

### 4.1 Command Summary

| Command | Purpose | Section |
| :------ | :------ | :-----: |
| `hello` / `hi` | Engine replies with its name, and optionally version and author | [6.1](#61-hello--hi) |
| `listopt` | Lists options | [6.2](#62-listopt) |
| `newgame` | Starts a new game silently | [6.3](#63-newgame) |
| `about` | Gives extra information about the engine | [6.4](#64-about) |
| `getopt` | Gets the value of a specific option | [6.5](#65-getopt) |
| `conf` | Edits the value of an option | [6.6](#66-conf) |
| `startplay` | Begins the play | [6.7](#67-startplay) |
| `srch` | Searches the position | [6.8](#68-srch) |
| `halt` | Terminates the search | [6.9](#69-halt) |
| `undo` | Removes the last move from the current position | [6.10](#610-undo) |
| `draw` | Offers a draw to the engine | [6.11](#611-draw) |
| `show` | Shows the board state in ASCII along with UTTTN and hash key | [6.12](#612-show) |
| `eval` | Shows the evaluation of the board | [6.13](#613-eval) |
| `bench` | Runs a benchmark | [6.14](#614-bench) |
| `resign` | Resigns the game | [6.15](#615-resign) |
| `bye` / `quit` / `exit` | The engine exits | [6.16](#616-bye--quit--exit) |

### 4.2 Error Summary

| Command | Error reply | Reason code | Condition |
| :------ | :---------- | :---------- | :-------- |
| `getopt` | `getopt bad unknown_option` | `unknown_option` | Unknown option name |
| `conf` | `conf bad <reason>` | `unknown_option` | Unknown option name |
| `conf` | `conf bad <reason>` | `out_of_range` | Value outside the permitted range |
| `conf` | `conf bad <reason>` | `bad_value` | Bad value |
| `startplay` | `startplay bad <reason>` | `illegal_move` | A malformed, out-of-range, occupied or otherwise illegal move |
| `startplay` | `startplay bad <reason>` | `illegal_utttn` | An invalid UTTTN string |
| `srch` | `srch bad bad_limit` | `bad_limit` | Invalid flag or argument |
| `undo` | `undo bad nothing_to_undo` | `nothing_to_undo` | There is no last move |
| `draw` | `draw bad game_over` | `game_over` | The game is already finished |
| `resign` | `resign bad game_over` | `game_over` | The game is already over |

---

## 5. Commands

### 5.1 `hello` / `hi`

```text
>> hello
>> hi
<< hello myname <name> [<version>] [author <author…>]
```

| Reply field | Required | Description |
| :---------- | :------: | :---------- |
| `<name>` | Yes | Engine name |
| `<version>` | No | Engine version |
| `author <author…>` | No | Everything after author is the author string (may contain spaces) |

### 5.2 `listopt`

```text
>> listopt
<< <name> type int  def <n>      min <min> max <max>
<< <name> type list <v1>, <v2>, … def "<default>"
<< <name> type path def <path-or-<empty>>
<< <name> type bool def true|false
<< listoptend
```

| Option type | Fields after the type |
| :---------- | :-------------------- |
| `int` | `def <n>`, `min <min>`, `max <max>` |
| `list` | `<v1>, <v2>, …`, `def "<default>"` |
| `path` | `def <path-or-<empty>>` |
| `bool` | `def true\|false` |

> [!IMPORTANT]
> - The reply is terminated by `listoptend`.
> - The four type-line shapes are the only legal ones. The GUI may tolerate unknown option names.
> - `list`-type values are comma-separated quoted strings. `def` selects the default.
> - A path default of `<empty>` means a empty string or path.

Option names may contain spaces (for example, `Move Overhead`).

The `GridSupport` values depend on what the engine implements. Those shown here are examples, and an engine may list others, such as `"3x3x3"`.

For example:

```
>> listopt
<< GridSupport type list "3x3", "4x4", "5x5" def "3x3"
<< Threads type int def 1 min 1 max 1024
<< Hash type int def 16 min 1 max 33554432
<< Move Overhead type int def 20 min 0 max 5000
<< MultiPV type int def 1 min 1 max 64
<< EndgameTBPath type path def <empty>
<< EvalFile type path def 4311a617a415f2e1.nn3u
<< listoptend
```

### 5.3 `newgame`

`newgame` starts a new game silently. The board uses the grid selected with the `GridSupport` option. If none has been configured, it defaults to 3x3.

### 5.4 `about`

`about` gives extra information about the engine.

```
>> about
<< about <name> <version>
<< about author <author…>
<< about desc <one-line description>
<< about end
```

> [!IMPORTANT]
> All four lines are required. The reply ends with `about end`.

### 5.5 `getopt`

`getopt` gets the value of a specific option.

```
>> getopt <name>
<< <name> val <value>
>> getopt ABC
<< getopt bad unknown_option
```

`<value>` may be quoted for list/path types; uses the same rendering as `listopt`.

### 5.6 `conf`

`conf` edits the value of an option. The option name is everything between `conf` and the `val` or `sel` keyword.

```
>> conf <name> val <value>      ; int, path, bool
>> conf <name> sel <value>      ; list
<< confok set <name> to <value>.
<< confok Selected <value> Grid.
<< conf bad <reason>
```

Use `val` for `int`, `path` and `bool` options, and `sel` for `list` options. `<reason>` is `unknown_option`, `out_of_range` or `bad_value`.

```text
>> conf Threads val 4
<< confok set Threads to 4.
>> conf GridSupport sel 3x3
<< confok Selected 3x3 Grid.
>> conf Hash val -1
<< conf bad out_of_range
>> conf Hash val 9999999999999
<< conf bad out_of_range
>> conf ABC val 1
<< conf bad unknown_option
```

### 5.7 `startplay`

`startplay` begins the play.

```
>> startplay
>> startplay place <x move> <o move> ...
>> startplay utttn <utttn>
<< startplay bad <reason>       ; illegal_move, illegal_utttn
```

Three forms:

| Form | Effect |
| :--- | :----- |
| `startplay` (no args) | Resets the position |
| `startplay place <x move> <o move> ...` | Plays the moves from the starting position |
| `startplay utttn <utttn>` | Loads the UTTTN string |

> [!WARNING]
> | `<reason>` | Cause |
> | :--------- | :---- |
> | `illegal_move` | A malformed, out-of-range, occupied or otherwise illegal move |
> | `illegal_utttn` | An invalid UTTTN string |
>
> A rejected command leaves the board as it was. For example, if `startplay place 41 33 12` is rejected, none of those three moves is applied.

### 5.8 `srch`

```text
>> srch [<flags>...]
```

#### 5.8.1 Flags

| Flag | Meaning |
| :--: | :------ |
| `otime <ms>` | O's time in milliseconds |
| `xtime <ms>` | X's time in milliseconds |
| `oinc <ms>` | O's increment per move |
| `xinc <ms>` | X's increment per move |
| `mtg <n>` | moves remaining to next extra time (if omitted with otime/xtime, sudden death) |
| `movetime <ms>` | search for exactly `<ms>` of wall-clock time |
| `depth <n>` | search `<n>` plies deep |
| `nodes <n>` | search at most `<n>` nodes |
| `win <x>` | search for a forced win in `<x>` full moves |
| `moves <move> [<move> ...]` | restrict root moves to any number of legal moves for the side to play, while the game is in progress |
| `infinite` | search until `halt` is received or until max depth `81` |
| `perft <n>` | run a perft test to depth `<n>` |

> [!WARNING]
> The only error is `srch bad bad_limit` if there is an invalid flag or argument.

#### 5.8.2 Example Search

```
>> srch otime 6000 xtime 6000 oinc 150 xinc 150 mtg 40
<< info Using 1 thread
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 84 nps 84000 score cb 44 usedhash 0 tbhits 0 time 1 moves 51
<< depth 2 actdepth 2 multipv 1 nodes 336 nps 84000 score cb 39 usedhash 0 tbhits 0 time 4 moves 24 79
<< depth 3 actdepth 3 multipv 1 nodes 1345 nps 149444 score cb 85 usedhash 0 tbhits 0 time 9 moves 17 40 29
<< depth 4 actdepth 5 multipv 1 nodes 3620 nps 212941 score cb 56 usedhash 3 tbhits 0 time 17 moves 33 27 70 28
<< depth 5 actdepth 6 multipv 1 nodes 7456 nps 286769 score cb 106 usedhash 3 tbhits 0 time 26 moves 51 80 67 29 6
<< depth 6 actdepth 7 multipv 1 nodes 23026 nps 451490 score cb 67 usedhash 12 tbhits 0 time 51 moves 33 25 66 34 1 20
<< depth 7 actdepth 8 multipv 1 nodes 38926 nps 480567 score cb 81 usedhash 19 tbhits 0 time 81 moves 33 18 53 77 68 49 73
<< depth 8 actdepth 9 multipv 1 nodes 57085 nps 492112 score cb 90 usedhash 23 tbhits 0 time 116 moves 33 26 69 52 74 68 51 61
<< depth 9 actdepth 11 multipv 1 nodes 105119 nps 507821 score cb 81 usedhash 33 tbhits 0 time 207 moves 33 18 52 66 45 36 25 64 37
<< best 33 pred 18
```

#### 5.8.3 Output Fields

| Field | Meaning |
| :---- | :------ |
| `score cb <s>` | Centiboard evaluation of the board. Extreme values may indicate a forced win/loss; engines may instead use `score win <n>`/`score -win <n>` where `n` is full moves until win. |
| `moves` | The principal variation (PV) at that depth |
| `best <move>` | The chosen move. Always sent at the end of a search. |
| `pred <move>` | The expected reply. Optional. |

> [!IMPORTANT]
> - `pred` is sent only when the PV has at least 2 moves and the game is not over. This also applies when `halt` stops a search.
> - If the game is over or there is no legal move at the root, the reply is `best 0000`.

#### 5.8.4 Example Perft Search

<details>
<summary><code>srch perft 1</code> (full output)</summary>

```
>> srch perft 1
<< 1: 1
<< 2: 1
<< 3: 1
<< 10: 1
<< 11: 1
<< 12: 1
<< 19: 1
<< 20: 1
<< 21: 1
<< 4: 1
<< 5: 1
<< 6: 1
<< 13: 1
<< 14: 1
<< 15: 1
<< 22: 1
<< 23: 1
<< 24: 1
<< 7: 1
<< 8: 1
<< 9: 1
<< 16: 1
<< 17: 1
<< 18: 1
<< 25: 1
<< 26: 1
<< 27: 1
<< 28: 1
<< 29: 1
<< 30: 1
<< 37: 1
<< 38: 1
<< 39: 1
<< 46: 1
<< 47: 1
<< 48: 1
<< 31: 1
<< 32: 1
<< 33: 1
<< 40: 1
<< 41: 1
<< 42: 1
<< 49: 1
<< 50: 1
<< 51: 1
<< 34: 1
<< 35: 1
<< 36: 1
<< 43: 1
<< 44: 1
<< 45: 1
<< 52: 1
<< 53: 1
<< 54: 1
<< 55: 1
<< 56: 1
<< 57: 1
<< 64: 1
<< 65: 1
<< 66: 1
<< 73: 1
<< 74: 1
<< 75: 1
<< 58: 1
<< 59: 1
<< 60: 1
<< 67: 1
<< 68: 1
<< 69: 1
<< 76: 1
<< 77: 1
<< 78: 1
<< 61: 1
<< 62: 1
<< 63: 1
<< 70: 1
<< 71: 1
<< 72: 1
<< 79: 1
<< 80: 1
<< 81: 1
<< 
<< Nodes searched: 81 (19 ms)
```

</details>

### 5.9 `halt`

`halt` terminates the search, and the engine replies with `best` (see [6.8.3](#683-output-fields)). It is ignored if no search is running.

### 5.10 `undo`

`undo` removes the last move from the current position. If there is no last move, return error `undo bad nothing_to_undo`.

`<last move>` is the latest move still on the board after the undo.

| Condition | Reply |
| :-------- | :---- |
| Moves remain after the undo | `Undo successful to <last move> (<UTTTN>)` |
| The first move was undone | `Undo successful to startpos (<startpos UTTTN>)` |
| There is no move to undo | `undo bad nothing_to_undo` |

For example, X plays `41` and O plays `33`. `undo` removes `33` and returns to the position after X's move:

```
>> startplay place 41 33
>> undo
<< Undo successful to 41 (9/9/9/9/4X4/9/9/9/9 o 5 1)
```

### 5.11 `draw`

`draw` offers a draw to the engine.

```
>> draw
<< Draw offer rejected
>> draw
<< Draw offer accepted
>> draw
<< draw bad game_over
```

> [!IMPORTANT]
> The engine decides whether to accept. Rejection is normal in the opening (e.g., moves 1-4) and in positions where one side has a large advantage; engines should document their policy. If the position is near-drawish, it accepts. `draw bad game_over` is returned if the game is already finished.

### 5.12 `show`

`show` shows the board state in ASCII along with UTTTN and hash key. For a starting position:

```
>> show
<< 
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<< 
<< UTTTN: 9/9/9/9/9/9/9/9/9 x - 1
<< Key: AC00861F7530C137
```

### 5.13 `eval`

`eval` shows the evaluation of the board. For example:

```
>> eval
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< 
<< 
<< NN3U network contributions (Normalized, X to move)
<< +------------+------------+
<< |   Bucket   | Evaluation |
<< +------------+------------+
<< |  0         |  +  0.23   | <-- this bucket is used
<< |  1         |  +  0.00   |
<< |  2         |  +  0.00   |
<< +------------+------------+
<< 
<< NN3U evaluation          +23 (side to move, internal units)
<< NN3U evaluation        +0.23 (X side)
<< Final evaluation       +0.23 (X side) [with scaled NN3U, ...]
```

### 5.14 `bench`

`bench [<depth>]` runs a benchmark over a set of positions. The optional argument sets the search depth.

```
>> bench
<< info Using 1 thread
<< 
<< Position 1: 1/50 (9/9/9/9/9/9/9/9/9 x - 1)
<< info Using 1 thread
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 84 nps 84000 score cb 44 usedhash 0 tbhits 0 time 0 moves 51
<< depth 2 actdepth 2 multipv 1 nodes 336 nps 336000 score cb 39 usedhash 0 tbhits 0 time 1 moves 24 79
<< depth 3 actdepth 3 multipv 1 nodes 1345 nps 448333 score cb 85 usedhash 0 tbhits 0 time 3 moves 17 40 29
<< depth 4 actdepth 5 multipv 1 nodes 3620 nps 452500 score cb 56 usedhash 3 tbhits 0 time 8 moves 33 27 70 28
<< depth 5 actdepth 6 multipv 1 nodes 7456 nps 532571 score cb 106 usedhash 3 tbhits 0 time 14 moves 51 80 67 29 6
<< depth 6 actdepth 7 multipv 1 nodes 23026 nps 523318 score cb 67 usedhash 12 tbhits 0 time 44 moves 33 25 66 34 1 20
<< best 33 pred 25
<< 
<< ...
<< 
<< ===========================
<< Total time (ms) : 2382
<< Nodes searched  : 718297
<< Nodes/second    : 301552
<< 
```

### 5.15 `resign`

`resign` is sent by the user and resigns the user's side. It can be sent at any time while the game is in progress. The reply names the winner:

```
>> resign
<< Opponent resigned, player O won
```

If the game is already over:

```
>> resign
<< resign bad game_over
```

### 5.16 `bye` / `quit` / `exit`

The engine exits after typing any one of these three commands.

---

## Appendix A. Example Full Session

```
>> hello
<< hello myname QuantumOX 1.0.0 author CoderTheSheriff
>> about
<< about QuantumOX 1.0.0
<< about author CoderTheSheriff
<< about desc Ultimate Tic Tac Toe engine using Centiboard evaluation and alpha-beta search
<< about end
>> listopt
<< GridSupport type list "3x3", "4x4", "5x5" def "3x3"
<< Threads type int def 1 min 1 max 1024
<< Hash type int def 16 min 1 max 33554432
<< Move Overhead type int def 20 min 0 max 5000
<< MultiPV type int def 1 min 1 max 64
<< EndgameTBPath type path def <empty>
<< EvalFile type path def 4311a617a415f2e1.nn3u
<< listoptend
>> getopt Threads
<< Threads val 1
>> conf Threads val 4
<< confok set Threads to 4.
>> conf GridSupport sel 3x3
<< confok Selected 3x3 Grid.
>> newgame
>> startplay
>> startplay place 41
>> srch depth 5
<< info Using 4 threads
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 8 nps 8000 score cb 12 usedhash 0 tbhits 0 time 1 moves 40
<< depth 2 actdepth 2 multipv 1 nodes 37 nps 12333 score cb -29 usedhash 1 tbhits 0 time 3 moves 31 10
<< depth 3 actdepth 3 multipv 1 nodes 63 nps 15750 score cb -12 usedhash 1 tbhits 0 time 4 moves 31 10 30
<< depth 4 actdepth 4 multipv 1 nodes 105 nps 17500 score cb -12 usedhash 1 tbhits 0 time 6 moves 31 10 30 9
<< depth 5 actdepth 5 multipv 1 nodes 175 nps 25000 score cb -12 usedhash 1 tbhits 0 time 7 moves 31 10 30 9 26
<< best 31 pred 10
>> startplay place 41 33 12
>> startplay bad illegal_move
>> startplay place 41 33
>> srch depth 5
<< info Using 4 threads
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 9 nps 9000 score cb 37 usedhash 0 tbhits 0 time 0 moves 9
<< depth 2 actdepth 2 multipv 1 nodes 26 nps 13000 score cb 29 usedhash 1 tbhits 0 time 2 moves 9 26
<< depth 3 actdepth 3 multipv 1 nodes 66 nps 22000 score cb 37 usedhash 1 tbhits 0 time 3 moves 9 26 69
<< depth 4 actdepth 4 multipv 1 nodes 155 nps 31000 score cb 26 usedhash 1 tbhits 0 time 5 moves 9 26 78 81
<< depth 5 actdepth 5 multipv 1 nodes 201 nps 33500 score cb 23 usedhash 1 tbhits 0 time 6 moves 9 26 59 4 21
<< best 9 pred 26
>> srch infinite
<< info Using 4 threads
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 9 nps 9000 score cb 23 usedhash 0 tbhits 0 time 0 moves 9
<< depth 2 actdepth 2 multipv 1 nodes 26 nps 13000 score cb 23 usedhash 1 tbhits 0 time 2 moves 9 26
<< depth 3 actdepth 3 multipv 1 nodes 59 nps 19666 score cb 16 usedhash 1 tbhits 0 time 3 moves 9 26 76
<< depth 4 actdepth 4 multipv 1 nodes 118 nps 23600 score cb 25 usedhash 1 tbhits 0 time 5 moves 9 26 69 44
<< depth 5 actdepth 5 multipv 1 nodes 183 nps 26142 score cb 38 usedhash 2 tbhits 0 time 7 moves 9 26 59 23 78
<< depth 6 actdepth 6 multipv 1 nodes 458 nps 50888 score cb 38 usedhash 2 tbhits 0 time 9 moves 9 26 59 23 78 70
<< depth 7 actdepth 8 multipv 1 nodes 946 nps 72769 score cb 38 usedhash 2 tbhits 0 time 13 moves 9 26 59 23 78 70 30
<< depth 8 actdepth 13 multipv 1 nodes 6862 nps 201823 score cb 38 usedhash 8 tbhits 0 time 34 moves 9 26 59 23 78 70 29 4 21 80 77
<< depth 9 actdepth 14 multipv 1 nodes 18113 nps 278661 score cb 38 usedhash 29 tbhits 0 time 65 moves 9 26 59 23 78 70 29 4 21
<< depth 10 actdepth 16 multipv 1 nodes 35118 nps 313553 score cb 36 usedhash 51 tbhits 0 time 112 moves 9 26 59 23 78 80 58 1 2 4 11
<< depth 11 actdepth 16 multipv 1 nodes 50371 nps 329222 score cb 32 usedhash 70 tbhits 0 time 153 moves 9 26 59 23 78 81 70 37 29 4 3
<< halt
<< best 9 pred 26
>> show
<< 
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   | O | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   | X |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<<  |   |   |   | |   |   |   | |   |   |   |
<<  +---+---+---+ +---+---+---+ +---+---+---+
<< 
<< UTTTN: 9/9/9/5O3/4X4/9/9/9/9 x 3 2
<< Key: 8118EECBEE487AFF
>> eval
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< 
<< 
<< NN3U network contributions (Normalized, X to move)
<< +------------+------------+
<< |   Bucket   | Evaluation |
<< +------------+------------+
<< |  0         |  -  0.28   | <-- this bucket is used
<< |  1         |  +  0.00   |
<< |  2         |  +  0.00   |
<< +------------+------------+
<< 
<< NN3U evaluation          -28 (side to move, internal units)
<< NN3U evaluation        -0.28 (X side)
<< Final evaluation       -0.28 (X side) [with scaled NN3U, ...]
>> undo
<< Undo successful to 41 (9/9/9/9/4X4/9/9/9/9 o 5 1)
>> undo
<< Undo successful to startpos (9/9/9/9/9/9/9/9/9 x - 1)
>> undo
<< undo bad nothing_to_undo
>> draw
<< Draw offer rejected
>> newgame
>> startplay
>> resign
<< Opponent resigned, player O won
>> bench 4
<< info Using 4 threads
<< 
<< Position 1: 1/50 (9/9/9/9/9/9/9/9/9 x - 1)
<< info Using 4 threads
<< info NN3U Evaluation using 4311a617a415f2e1.nn3u (2.70MiB, (2656, 512x2, 3x32, 3x32, 3x32, 3x1))
<< depth 1 actdepth 1 multipv 1 nodes 84 nps 84000 score cb 44 usedhash 0 tbhits 0 time 1 moves 51
<< depth 2 actdepth 2 multipv 1 nodes 184 nps 92000 score cb 85 usedhash 0 tbhits 0 time 2 moves 17 40
<< depth 3 actdepth 3 multipv 1 nodes 523 nps 130750 score cb 85 usedhash 0 tbhits 0 time 4 moves 17 40 29
<< depth 4 actdepth 4 multipv 1 nodes 1908 nps 238500 score cb 60 usedhash 2 tbhits 0 time 8 moves 33 26 76 75
<< best 33 pred 26
<< 
<< ...
<< 
<< ===========================
<< Total time (ms) : 898
<< Nodes searched  : 668910
<< Nodes/second    : 744888
>> bye
```
