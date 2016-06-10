## Memory
- **`void *virtual_reserve(void* ptr, u32 size);`**
### `void *virtual_commit(void *ptr, u32 size);`

- `void virtual_decommit(void *ptr, u32 size);`
- `void virtual_free(void *ptr, u32 size);`
- `void *virtual_alloc(void* ptr, u32 size);`

- `void bank_init(Bank *bank, u32 capacity);`
- `void bank_clear(Bank *bank);`
- `void *bank_push(Bank *bank, u32 size);`
- `void bank_pop(Bank *bank, void *ptr);`