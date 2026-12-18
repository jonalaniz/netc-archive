+++
date = '2026-12-17T05:20:43-06:00'
draft = true
title = 'Demystifying Vim'
+++

## Contents

## Overview

Opened Vim weeks ago and still haven't been able to get out? This short guide will give you the basics to survive using the Vim text editor.

For more information, check out the official [Vim Documentation](https://www.vim.org/docs.php) and for a fun game that teaches you the basics, check out [Vim Adventure](https://vim-adventures.com/).

## Modes

Vim utilizes a Terminal User Interface (TUI), and therefore relies soely on keyboard commands for useage. The basic philosophy of Vim is that you operate in different modes to do different tasks in your document. The basic modes are as follows:

- **Normal Mode:** Navigate and issue commands.
- **Insert Mode:** Type text.
- **Visual Mode:** Select text.
- **Command-line Mode:** Save, quit, search, configure.

*Note: When in doubt, press `Esc` to return to Normal Mode*

### Normal Mode

By default, Vim opens in Normal mode. 

#### Navigation

The following keys will move you around the document one character at a time:

| Key | Action      |
| --- | ----------- |
|  h  | Move left   |
|  j  | Move down   |
|  k  | Move up     |
|  l  | Move right  |

You can move around faster within the document by using the following keys:

| Key | Action                         |
| --- | ------------------------------ |
|  w  | Jump forward one word          |
|  b  | Jump backward one word         |
|  e  | Jump to the end of word        |
|  0  | Move to beginning of line      |
|  ^  | First non-whitespace character |
|  $  | End of line                    |
|  gg | Begenning of file              |
|  G  | End of file                    |
