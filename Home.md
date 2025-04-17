# Welcome to the memoryprocess Wiki!

This Wiki provides detailed documentation and usage examples for the `memoryprocess` library, a Bun-native package for reading and writing Windows process memory using Bun FFI.

## Quick Links

*   **[API Reference](wiki/API-Reference)**: Detailed documentation for all exported functions and types.
*   **[Usage Examples](wiki/Usage-Examples)**: Practical examples demonstrating how to use the library. _(Coming Soon!)_
*   **[Data Types Explained](wiki/Data-Types-Explained)**: In-depth information about the supported memory data types. _(Coming Soon!)_

## Overview

`memoryprocess` allows you to interact with the memory space of other running processes on Windows directly from your Bun applications. This is achieved by leveraging Bun's fast Foreign Function Interface (`bun:ffi`) to call native Windows API functions.

**Key Features:**

*   Open and close processes by name or ID.
*   Read memory from specific addresses using various data types.
*   Write memory to specific addresses using various data types.
*   Built specifically for the **Bun runtime** on **Windows**.

## Getting Started

Please refer to the main project [README.md](https://github.com/JoShMiQueL/memoryprocess/blob/beta/README.md) for installation instructions and a basic overview.

Use the links above or the sidebar navigation (on GitHub) to explore the detailed documentation.