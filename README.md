#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <math.h>

// Функция для ввода вещественного числа (понимает и точку, и запятую)
double read_double() {
    char buf[64];
    scanf("%63s", buf);
    for (int i = 0; buf[i]; i++) {
        if (buf[i] == ',') buf[i] = '.';
    }
    return atof(buf);
}

// Шаг 4: Заполнение массива по функции из 8 лабы
// y = exp(x) - 2.0 - pow(x, 2)
double* full_elements(double *ptr_array, int size, double h) {
    double a = -1.0; // начало интервала (как в вашем примере)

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

// Шаг 6: Вывод элементов массива
int put_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return -1;
    for (int i = 0; i < size; i++) {
        printf("%.2f ", ptr_array[i]);
    }
    printf("\n");
    return 0;
}

// Шаг 9: Функция из ДЗ к лаб. 13 (среднее между min и max), адаптирована под double
void calc_average_between_min_max(double *arr, int n) {
    int min_idx = 0, max_idx = 0;
    for (int i = 1; i < n; i++) {
        if (arr[i] < arr[min_idx])
            min_idx = i;
        if (arr[i] > arr[max_idx])
            max_idx = i;
    }

    int left = min_idx < max_idx ? min_idx : max_idx;
    int right = min_idx > max_idx ? min_idx : max_idx;

    if (right - left > 1) {
        double sum = 0.0;
        int count = 0;
        for (int i = left + 1; i < right; i++) {
            sum += arr[i];
            count++;
        }
        printf("Среднее между min и max: %.2f\n", sum / count);
    } else {
        printf("Нельзя вычислить\n");
    }
}

// Таблица (Шаг 4 из лаб. 13)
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
    double h;

    // Шаг 2: Ввод количества элементов
    printf("Введите количество элементов массива: ");
    if (scanf("%d", &size) != 1 || size < 2) {
        puts("Некорректный размер. Должно быть >= 2");
        return -1;
    }

    // Ввод шага (с поддержкой точки и запятой)
    printf("Введите шаг h: ");
    h = read_double();
    if (h <= 0) {
        puts("Ошибка: шаг должен быть больше нуля");
        return -1;
    }

    // Шаг 3: Выделение памяти
    ptr_array = (double*)malloc(size * sizeof(double));
    if (ptr_array == NULL) {
        puts("Error");
        return -1;
    }

    // Шаг 4: Заполнение
    full_elements(ptr_array, size, h);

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

    // Таблица
    print_table(ptr_array, processed_array, size);

    // Шаг 9: Вызов функции из 13 лабы
    calc_average_between_min_max(ptr_array, size);

    // Шаг 10: Освобождение памяти
    free(ptr_array);
    free(processed_array);

    return 0;
}
