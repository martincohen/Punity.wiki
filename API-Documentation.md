## Memory

### `void *virtual_reserve(void* ptr, u32 size);`

Reserves virtual memory of given `size`. If pointer `ptr` is not `0`, it'll try to allocate the memory at given address. Reserve is protected with `ASSERT`. The reserved memory cannot be used, you need to call `virtual_commit` to be able to use it.

### `void *virtual_commit(void *ptr, u32 size);`

Marks a portion of reserved memory (see `virtual_reserve`) of given `size` (lower or equal to reserved size) for use.

### `void virtual_decommit(void *ptr, u32 size);`

Marks a portion of commited memory (see `virtual_commit`) of given `size` as not used (but still reserved).

### `void virtual_free(void *ptr, u32 size);`

Releases memory.

### `void *virtual_alloc(void* ptr, u32 size);`

- `void bank_init(Bank *bank, u32 capacity);`
- `void bank_clear(Bank *bank);`
- `void *bank_push(Bank *bank, u32 size);`
- `void bank_pop(Bank *bank, void *ptr);`