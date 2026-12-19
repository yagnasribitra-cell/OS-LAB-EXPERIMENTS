# Operating Systems Lab – Practical Session 3

## Topic: System Calls

### Aim
To implement and execute process management and file I/O system calls using Python in Ubuntu Linux.

---

## Program 1: Process System Calls

**File Name:** `process_calls.py`

### System Calls Used

| System Call | Description |
|---|---|
| `fork()` | Creates a child process. |
| `exec()` | Replaces the current process with a new program. |
| `wait()` | Makes the parent wait for the child process. |
| `getpid()` | Returns the current process ID. |
| `getppid()` | Returns the parent process ID. |

### Execution

```bash
python3 process_calls.py
```

### Output Screenshot

![Process System Calls Output](screenshots/process_calls_output.png)

---

## Program 2: File Copy Using I/O System Calls

**File Name:** `file_copy.py`

### System Calls Used

| System Call | Description |
|---|---|
| `open()` | Opens a file. |
| `read()` | Reads data from a file. |
| `write()` | Writes data into a file. |
| `close()` | Closes an opened file. |

### Execution

```bash
python3 file_copy.py
```

### Verify the Output

```bash
cat destination.txt
```

### Output Screenshot

![File Copy Output](screenshots/file_copy_output.png)

---

## Project Structure

```text
OS-Lab-Practical-Session-3/
│
├── process_calls.py
├── file_copy.py
├── source.txt
├── destination.txt
├── README.md
│
└── screenshots/
    ├── process_calls_output.png
    └── file_copy_output.png
```

---

## Result

Thus, the process system calls `fork()`, `exec()`, `wait()`, `getpid()` and `getppid()` were successfully implemented and executed.

A Python program to copy a file using `open()`, `read()`, `write()` and `close()` system calls with appropriate error handling was also successfully executed.

---

**Subject:** Operating Systems Lab  
**Practical Session:** 03  
**Topic:** System Calls
