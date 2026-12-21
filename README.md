
#include <stdio.h>
#include <stdlib.h>

int main(void) {
    int choice;
    printf("1 - ввод с консоли\n2 - чтение из файла\nВыберите вариант: ");
    if (scanf("%d", &choice) != 1) {
        return 1;
    }

    const char *mode = (choice == 1) ? "w" : (choice == 2) ? "r" : NULL;
    if (mode == NULL) {
        printf("Неверный выбор\n");
        return 1;
    }

    FILE *f = fopen("input.txt", mode);
    if (f == NULL) {
        printf("Ошибка открытия файла\n");
        return 1;
    }

    double a;
    double sum = 0.0;
    int n = 0;

    if (choice == 1) {
        printf("Введите числа (для завершения введите букву):\n");
        while (1) {
            int r = scanf("%lf", &a);
            if (r == EOF || r == 0) {
                break;
            }
            fprintf(f, "%.10g\n", a);
            sum += a;
            n++;
        }
    }

    fclose(f);

    if (choice == 2) {
        f = fopen("input.txt", "r");
        if (f == NULL) {
            printf("Ошибка открытия файла\n");
            return 1;
        }

        while (1) {
            int r = fscanf(f, "%lf", &a);
            if (r == EOF || r == 0) {
                break;
            }
            sum += a;
            n++;
        }
        fclose(f);
    }

    if (n == 0) {
        printf("Нет чисел.\n");
        return 1;
    }

    double avg = sum / n;

    FILE *res = fopen("input_result1.txt", "w");
    if (res == NULL) {
        return 1;
    }
    fprintf(res, "%.2f\n", avg);
    fclose(res);

    printf("Среднее арифметическое: %.2f\n", avg);
    return 0;
}
