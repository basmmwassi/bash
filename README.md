# Copy File — HW2 (System Programming)

This repository contains my solution for Homework #2: **Copy File** (Shenkar, System Programming).

## Project Goal
A C program that copies the content of a source file into a destination file using **Linux System Calls only**.

## Requirements Implemented
- Written in **C**
- Uses **System Calls only**: `open`, `read`, `write`, `close` (and `access` for destination existence check)
- Validates exactly **two command-line arguments**: source and destination
- If destination file exists:
  - Prompts the user: overwrite? `(y/n)`
  - Re-prompts until a valid answer is provided
  - Cancels on `n`
  - Overwrites on `y` using `O_TRUNC`
- Copies data using a fixed-size internal buffer (chunks) for efficiency
- Handles errors and prints messages to **stderr** using `write(STDERR_FILENO, ...)`
- Single process (no multi-threading)

## Files
- `c.copy_my` — source code
- `Makefile` — build instructions
- `copy_my` — executable (built output)

## Build
```bash
make
