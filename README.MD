# Result.h
This minimalist header-only library tries to add Rust-like error handling into C.

Quick example:
```c
#define RESULT_IMPLEMENTATION
#include "result.h"

#include <stdlib.h>
#include <stdio.h>

Result(int) divide(int a, int b) {
    if (b == 0)
        Err(int, "Zero division is not allowed.");
    Ok(int, a / b);
}

int main() {
    Result(int) result = divide(10, 0);

    switch (result.status) {
    case RESULT_OK:
        printf("result: %d\n", result.as.value);
        break;
    case RESULT_ERR:
        fprintf(stderr, "Error: %s\n", result.as.err.msg);
        abort();
        break;
    }

    // OR

    int result_v = TRY(divide(69, 0)) CATCH(err) {
        fprintf(stderr, "Error: %s\n", err.msg);
        abort();
    }
    printf("result: %d\n", result_v);
}
```
