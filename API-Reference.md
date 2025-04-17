# API Reference

This page details the functions and types exported by the `memoryprocess` library.

## Functions

### `openProcess(processIdentifier: string | number): ProcessObject`

Opens a target process and returns information about it.

*   **Parameters:**
    *   `processIdentifier`: `string | number` - The name of the process executable (e.g., `"notepad.exe"`) or its Process ID (PID).
*   **Returns:**
    *   `ProcessObject`: An object containing information about the opened process. See [ProcessObject Interface](#processobject-interface) below.
*   **Throws:**
    *   An error if the process cannot be found or opened (e.g., due to permissions).

---

### `closeProcess(handle: number): void`

Closes the handle to a previously opened process, releasing resources.

*   **Parameters:**
    *   `handle`: `number` - The process handle obtained from `openProcess`.
*   **Returns:**
    *   `void`

---

### `readMemory(handle: number, address: number, dataType: MemoryDataType): number`

Reads data from a specific memory address in the target process.

*   **Parameters:**
    *   `handle`: `number` - The process handle obtained from `openProcess`.
    *   `address`: `number` - The memory address to read from.
    *   `dataType`: `MemoryDataType` - The type of data to read. See [MemoryDataType](#memorydatatype-type) below.
*   **Returns:**
    *   `number` - The value read from memory.
    *   ⚠️ **Important:** Currently, this function returns a `number` for *all* data types. For `string`/`str`, it returns the memory address (pointer) of the string, **not** the string content itself. Reading string content requires additional steps not yet implemented in this function.

---

### `writeMemory(handle: number, address: number, value: MemoryValueType, dataType: MemoryDataType): void`

Writes data to a specific memory address in the target process.

*   **Parameters:**
    *   `handle`: `number` - The process handle obtained from `openProcess`.
    *   `address`: `number` - The memory address to write to.
    *   `value`: `MemoryValueType` - The value to write. The type should correspond to the `dataType`. See [MemoryValueType](#memoryvaluetype-type) below.
    *   `dataType`: `MemoryDataType` - The type of data to write. See [MemoryDataType](#memorydatatype-type) below.
*   **Returns:**
    *   `void`
*   **Throws:**
    *   An error if the memory cannot be written (e.g., permissions, invalid address).

---

## Types and Interfaces

### `ProcessObject` Interface

Represents the information returned when a process is successfully opened.

```typescript
interface ProcessObject {
  dwSize: number;              // Size of the internal structure, in bytes (from PROCESSENTRY32)
  th32ProcessID: number;       // Process identifier (PID)
  cntThreads: number;          // Number of execution threads started by the process
  th32ParentProcessID: number; // PID of the parent process
  pcPriClassBase: number;      // Base priority class of threads created by this process
  szExeFile: string;           // Path to the executable file (limited length, from PROCESSENTRY32)
  handle: number;              // Process handle (obtained via OpenProcess)
  modBaseAddr: number;         // Base address of the process's primary module (from MODULEENTRY32)
}
```
*Defined in: [src/process.ts](https://github.com/JoShMiQueL/memoryprocess/blob/beta/src/process.ts)*

---

### `MemoryDataType` Type

A string literal type representing the supported data types for memory operations.

```typescript
export type MemoryDataType =
  | "byte" | "int8" | "char" // 8-bit signed
  | "ubyte" | "uint8" | "uchar" // 8-bit unsigned
  | "short" | "int16" // 16-bit signed
  | "ushort" | "uint16" | "word" // 16-bit unsigned
  | "int" | "int32" | "long" // 32-bit signed
  | "uint" | "uint32" | "ulong" | "dword" // 32-bit unsigned
  | "float" // 32-bit float
  | "double" // 64-bit float
  | "longlong" | "int64" // 64-bit signed (Uses BigInt internally)
  | "ulonglong" | "uint64" // 64-bit unsigned (Uses BigInt internally)
  | "bool" // 1 byte (0 or 1)
  | "string" | "str"; // Null-terminated UTF-8 string
```
*Defined in: [src/memory.ts](https://github.com/JoShMiQueL/memoryprocess/blob/beta/src/memory.ts)*

---

### `MemoryValueType` Type

Represents the possible JavaScript value types corresponding to `MemoryDataType` when writing memory.

```typescript
export type MemoryValueType = number | string | boolean;
```
*Defined in: [src/memory.ts](https://github.com/JoShMiQueL/memoryprocess/blob/beta/src/memory.ts)*