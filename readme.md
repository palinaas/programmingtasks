
#include <stdio.h>

int main() {
    int m = 200;

    long long p0 = 1;
    long long p1 = 1;
    long long p2 = 1;
    long long next;

    printf("Padovan sequence:\n");
    printf("1 1 1 ");

    for (int i = 3; ; i++) {
        next = p0 + p1;

        if (next > m) {
            break;
        }

        printf("%lld ", next);

        p0 = p1;
        p1 = p2;
        p2 = next;
    }

    printf("\n");

    return 0;
}

