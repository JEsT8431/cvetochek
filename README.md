
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    FILE *out = fopen("input.txt", "w");
    if (out == NULL) {
        return 1;
    }

    double a;
    printf("Введите числа (для завершения введите букву):\n");
    while (1) {
        int r = scanf("%lf", &a);
        if (r == EOF) {
            break;
        }
        if (r == 0) {
            break;
        }
        fprintf(out, "%.10g\n", a);
    }
    fclose(out);

    FILE *in = fopen("input.txt", "r");
    if (in == NULL) {
        return 1;
    }

    double sum = 0.0;
    int n = 0;

    while (1) {
        int r = fscanf(in, "%lf", &a);
        if (r == EOF) {
            break;
        }
        if (r == 0) {
            break;
        }
        sum += a;
        n++;
    }
    fclose(in);

    if (n == 0) {
        printf("В файле нет чисел.\n");
        return 1;
    }

    FILE *res = fopen("input_result1.txt", "w");
    if (res == NULL) {
        return 1;
    }

    fprintf(res, "%.2f\n", sum / n);
    fclose(res);

    printf("Среднее арифметическое: %.2f\n", sum / n);
    return 0;
}
