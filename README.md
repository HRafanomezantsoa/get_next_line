*This project has been created as part of the 42 curriculum by njrafano.*

# get_next_line

## Description

**get_next_line** is a project designed to implement a function that reads a file line by line from a file descriptor.

The main goal is to create the following function:

```c
char *get_next_line(int fd);
```
Each call to this function must return the next line from the given file descriptor, including the newline character (`\n`) if it exists.  

The function must:
- Handle various `BUFFER_SIZE` values
- Work with files of any size
- Return `NULL` at end-of-file or in case of error
- Avoid memory leaks
- Preserve unread data between calls using a static variable

This project introduces important concepts such as:
- File descriptors
- Static variables
- Buffered reading
- Memory allocation and management
- Handling partial reads

---

## Instructions

### Compilation

```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c
```
### With a test main
```bash
cc -Wall -Wextra -Werror -D BUFFER_SIZE=42 \
get_next_line.c get_next_line_utils.c main.c -o gnl
```
### Execution
```bash
./gnl file.txt
```
## Algorithm Explanation and Justification

### Chosen Approach

We use a **static buffer (stash)** to store leftover characters between calls. This allows the function to remember data that was read from the file but not yet returned as a complete line.

### Step-by-step logic

1. **Validation**
   - Check if `fd` is valid
   - Ensure `BUFFER_SIZE > 0`

2. **Reading Phase**
   - Allocate a temporary buffer of size `BUFFER_SIZE`
   - Read from the file descriptor into the buffer
   - Append the read content to the static stash
   - Continue reading until:
     - A newline character `\n` is found, or
     - End-of-file is reached

3. **Extraction Phase**
   - Extract characters from the stash up to and including the first newline (if present)
   - Allocate memory for this line and return it

4. **Cleaning Phase**
   - Remove the extracted line from the stash
   - Keep the remaining characters for the next call to `get_next_line`

### Why This Algorithm?

- Minimizes the number of `read()` system calls
- Ensures no characters are lost between function calls
- Supports lines longer than `BUFFER_SIZE`
- Works correctly even when `BUFFER_SIZE = 1`
- Provides safe memory management and avoids leaks

### Complexity

- **Time complexity:** O(n) per line, where n is the length of the line  
- **Space complexity:** O(n) for storing the current line and any leftover stash

---

## Technical Choices

- Static variable to preserve state between function calls  
- Custom string functions (`ft_strlen`, `ft_strjoin`, `ft_strdup`, etc.) to avoid using forbidden standard library functions  
- Explicit memory allocation and deallocation  
- Full error checking (invalid `fd`, `read()` errors, memory allocation failures)  
- No memory leaks

---

## Error Handling

The function correctly handles:

- Invalid file descriptors
- `BUFFER_SIZE <= 0`
- Errors returned by `read()`
- Memory allocation failures
- End-of-file
- Files without a final newline

---

## Resources

### Documentation

- `man 2 read`  
- `man 3 malloc`  
- `man 3 free`  
- 42 subject PDF

### Tutorials & References

- C memory management best practices  
- Articles on buffered file reading

### Use of Artificial Intelligence

AI tools were used to help understand certain C concepts and standard library functions, and to learn topics that were unfamiliar before starting the project.

The **core algorithm, memory management, and implementation** were fully understood, manually written, and validated. AI was **not used to write production code blindly**.
