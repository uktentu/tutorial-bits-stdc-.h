# Enable bits/stdc++.h on macOS (Apple Silicon / Intel)

> ⚠️ This is a **non-standard workaround** intended mainly for competitive programming.
> Do **not** use this approach for production or professional C++ projects.

---

## Steps

### 1. Navigate to include directory

```bash
cd /usr/local/include
```

### 2. Create `bits` directory

```bash
sudo mkdir bits
cd bits
```

### 3. Create `stdc++.h`

```bash
sudo touch stdc++.h
sudo vim stdc++.h
```

### 4. Paste the following content from here in the repo `stdc++.h` into the file created in local.

Save and exit.

---

## Verification

### 1. Confirm file exists

```bash
ls /usr/local/include/bits
```

Expected:

```
stdc++.h
```

### 2. Create test file

```bash
touch test.cpp
```

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    vector<int> v = {1, 2, 3};
    cout << accumulate(v.begin(), v.end(), 0) << endl;
}
```

### 3. Compile & run

```bash
g++ test.cpp -std=c++17
./a.out
```

Expected output:

```
6
```

---

## Notes

- This does **not** install GCC
- This does **not** make Clang fully GCC-compatible
- Intended only for quick local builds and CP-style code

---
