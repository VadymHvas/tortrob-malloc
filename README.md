# Custom Memory Allocator
A simple memory allocator in C.
It supports dynamic allocation and deallocation
with free block management and memory compaction.
This project was created for educational purposes
to explore how memory allocators works behind the scenes

---

## Features
- `trb_malloc()` and `trb_free` equivalents
- Free block management (linked list approach)
- Memory coalescing
- Easy to read

---

## Build and Run
Compile with gcc (or any C compiler):
```bash
gcc tortrob-malloc.c -o tortrob-malloc
./tortrob-malloc
```

---

## Example
```c
#include "tortrob-malloc.h"

int main(void)
{
    void *ptr = trb_malloc(32);
    trb_free(ptr);
    return 0;
}
```

## How It Works?
The allocator manages memory inside the allocated buffer
on mmap using block headers that store basic 
information (size excluding header size, state, pointers to next and previous blocks)
and a free list (based on a linked list).
To search for free blocks, allocator works according to the first-fit strategy
and splits the block.

When block are freed, the allocator merges
adjacent free regions and can compact memory to
reduce fragmenation.

### General View Of The Block
```
_________________________________________________
|     Header      |                             |
| size      n     |                             |
| free      false |             DATA            |
| next      addr  |                             |
| prev      addr  |                             |
|________________ |_____________________________|
```

---

## Limitations
- No `realloc()` and `calloc()` support
- Works only within a fixed-size buffer
- Non thread-safe

---

## License
This project is licensed under the **MIT License**.

---

## Author
Developed by Vadym Hvas, low-level & tортроб enthusiast🖥️🐂.