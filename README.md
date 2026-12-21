
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *in = fopen("input.txt", "r");
    if (in == NULL) {
        return 1;
    }

    int a;
    double sum = 0.0;
    int n = 0;

    while (fscanf(in, "%d", &a) == 1) {
        sum += a;
        n++;
    }

    fclose(in);

    if (n == 0) {
        return 1;
    }

    FILE *out = fopen("input_result1.txt", "w");
    if (out == NULL) {
        return 1;
    }

    fprintf(out, "%.2f\n", sum / n);
    fclose(out);

    return 0;
}
