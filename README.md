#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <math.h>

// Шаг 4: Заполнение массива значениями по функции из 8 лабы (task4)
// y = exp(x) - 2.0 - pow(x, 2)
double* full_elements(double *ptr_array, int size) {
    double a, b;
    printf("Введите начало интервала a: ");
    scanf("%lf", &a);
    printf("Введите конец интервала b: ");
    scanf("%lf", &b);

    if (b <= a) {
        puts("Ошибка: конец интервала должен быть больше начала");
        return NULL;
    }

    double h = (b - a) / (size - 1); // шаг вычисляем из размера

    for (int i = 0; i < size; i++) {
        double x = a + i * h;
        ptr_array[i] = exp(x) - 2.0 - pow(x, 2);
    }
    return ptr_array;
}

// Шаг 5: Обработка элементов (Вариант 8: отбросить дробную часть)
double* calc_elements(double *ptr_array, int size) {
    double *new_array = (double*)malloc(size * sizeof(double));
    if (new_array == NULL) {
        puts("Error");
        return NULL;
    }

    for (int i = 0; i < size; i++) {
        new_array[i] = (double)((int)ptr_array[i]); // отбрасываем дробную часть
    }
    return new_array;
}

// Шаг 6: Вывод элементов
int put_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return -1;
    for (int i = 0; i < size; i++) {
        printf("%.2f ", ptr_array[i]);
    }
    printf("\n");
    return 0;
}

// Таблица по шагу 4 из 13 лабы
void print_table(double *orig, double *new_arr, int size) {
    printf("\n%-10s %-20s %-20s\n", "Индекс", "Исходное значение", "Новое значение");
    printf("----------------------------------------------------\n");
    for (int i = 0; i < size; i++) {
        printf("%-10d %-20.4f %-20.4f\n", i, orig[i], new_arr[i]);
    }
}

int main() {
    setlocale(LC_ALL, "RUS");

    double *ptr_array = NULL;
    double *processed_array = NULL;
    int size;

    // Шаг 2: Ввод размера
    printf("Введите количество элементов массива: ");
    if (scanf("%d", &size) != 1 || size < 2) {
        puts("Некорректный размер. Должно быть >= 2");
        return -1;
    }

    // Шаг 3: Выделение памяти
    ptr_array = (double*)malloc(size * sizeof(double));
    if (ptr_array == NULL) {
        puts("Error");
        return -1;
    }

    // Шаг 4: Заполнение
    if (full_elements(ptr_array, size) == NULL) {
        free(ptr_array);
        return -1;
    }

    // Шаг 5: Преобразование
    processed_array = calc_elements(ptr_array, size);
    if (processed_array == NULL) {
        free(ptr_array);
        return -1;
    }

    // Шаг 6: Вывод
    printf("\nИсходный массив:\n");
    put_elements(ptr_array, size);
    printf("\nПреобразованный массив (дробная часть отброшена):\n");
    put_elements(processed_array, size);

    // Таблица как в 13 лабе
    print_table(ptr_array, processed_array, size);

    // Шаг 10: Освобождение памяти
    free(ptr_array);
    free(processed_array);

    return 0;
}

