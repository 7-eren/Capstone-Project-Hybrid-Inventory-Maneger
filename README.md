# Hybrid Inventory Manager
**Capstone Portfolio Project** · C + C++ · Binary File Persistence

---

## Project Overview

A console-based inventory manager where the **data layer is written in pure C**
(structs, binary file I/O via `fread`/`fwrite`/`fseek`) and the **UI/menu layer
is written in C++** (class, `std::vector`, `std::sort`).
All records survive a restart because they are stored in `inventory.dat`.

```
include/
  inventory.h          ← shared C struct + extern-"C" API declarations
  InventoryManager.h   ← C++ class declaration

src/
  inventory.c          ← C backend  (binary file CRUD)
  InventoryManager.cpp ← C++ layer  (menu logic, STL usage)
  main.cpp             ← entry point (console menu)

Makefile
README.md
```

---

## Build Instructions

### Requirements
| Tool | Minimum version |
|------|----------------|
| gcc  | 8 (C17 support) |
| g++  | 8 (C++17 support) |
| make | 3.81 |

### Steps

```bash
# 1. Clone / unzip the project
cd capstone

# 2. Build  (objects go to build/, binary to ./inventory_manager)
make

# 3. Run
./inventory_manager

# 4. Or build and run in one step
make run

# 5. Clean everything (including the data file)
make clean
```

---

## Feature Summary

| Menu | Operation | C function called |
|------|-----------|-------------------|
| 1 | Add item | `add_item()` |
| 2 | View item by ID | `get_item()` |
| 3 | Update item | `update_item()` |
| 4 | Delete item (soft) | `delete_item()` |
| 5 | List all active items | `list_items()` |
| 6 | Exit | – |

* Items are sorted by **ID** before display (using `std::sort` + lambda).
* A second sort (by **name**) is available internally via `listItemsByName()`.
* Input validation re-asks on every bad value; the program never crashes on bad input.

---

## Test Cases

### TC-1 – Add 3 items, exit, restart, list still shows all 3
```
Run 1: Add ID=1 "Keyboard" qty=10 price=49.99
        Add ID=2 "Mouse"    qty=25 price=29.99
        Add ID=3 "Monitor"  qty=5  price=299.00
        Exit (option 6)
Run 2: List all → all 3 items appear   ✓
```

### TC-2 – Update persists after restart
```
Run 1: Update ID=2 → qty=50 price=24.99
        Exit
Run 2: View ID=2 → shows qty=50, price=24.99   ✓
```

### TC-3 – Deleted item does not appear in list or view
```
Delete ID=3
List all → only ID=1 and ID=2 shown   ✓
View ID=3 → "[!] No active item with ID 3"   ✓
```

### TC-4 – Duplicate ID is rejected
```
Add ID=1 "Headset" → "[!] Failed – ID 1 may already exist."   ✓
List all → no duplicate   ✓
```

### TC-5 – Invalid input is caught and re-prompted
```
Add item → enter ID = -5  → "[!] Must be a positive integer."
           enter ID = abc  → "[!] Must be a positive integer."
           enter ID = 4    → accepted   ✓
Add item → leave name blank → "[!] Name must not be empty."
           enter "USB Hub"  → accepted   ✓
Add item → enter quantity = -1 → "[!] Must be 0 or greater."
           enter quantity = 0  → accepted   ✓
```

---

## Design Notes

* **Binary layout** – every `Item` is written as exactly `sizeof(Item)` bytes, so
  record N is always at file offset `N × sizeof(Item)`. This makes `fseek`-based
  random access O(1).
* **Soft delete** – `is_deleted = 1` hides a record from all views without
  reclaiming disk space. IDs of deleted items cannot be reused (duplicate check
  scans all records, including deleted ones).
* **C/C++ boundary** – `extern "C"` in `inventory.h` prevents C++ name-mangling
  so the linker can find the C functions.
* **STL elements used** – `std::vector<Item>` (collect records) and `std::sort`
  with a lambda comparator (sort before display).
