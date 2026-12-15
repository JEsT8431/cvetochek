#include <stdio.h>
#include <stdlib.h>
#include <locale.h>
#include <time.h>

// Шаг 4: Заполнение массива значениями собственной функции (генерируем случайные числа)
double* full_elements(double *ptr_array, int size) {
    // Инициализация генератора случайных чисел
    srand(time(NULL));
    for (int i = 0; i < size; i++) {
        // Генерируем вещественные числа в диапазоне, например, от -10.0 до 10.0
        ptr_array[i] = (double)(rand() % 2001 - 1000) / 100.0;
    }
    return ptr_array;
}

// Шаг 5: Обработка элементов массива (логика из вашей лаб. 13)
double* calc_elements(double *ptr_array, int size) {
    if (size <= 0) return NULL;

    int min_idx = 0, max_idx = 0;
    for (int i = 1; i < size; i++) {
        if (ptr_array[i] < ptr_array[min_idx])
            min_idx = i;
        if (ptr_array[i] > ptr_array[max_idx])
            max_idx = i;
    }

    int left = min_idx < max_idx ? min_idx : max_idx;
    int right = min_idx > max_idx ? min_idx : max_idx;

    // Создаем новый массив для результата преобразования (по условию шага 5)
    double *result_array = (double*)malloc(sizeof(double));
    if (result_array == NULL) {
        puts("Error");
        return NULL;
    }

    if (right - left > 1) {
        double sum = 0.0;
        int count = 0;
        for (int i = left + 1; i < right; i++) {
            sum += ptr_array[i];
            count++;
        }
        result_array[0] = sum / count;
    } else {
        result_array[0] = 0.0; // Если элементов между min и max нет
    }

    return result_array;
}

// Шаг 6: Печать элементов массива
int put_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return -1;
    for (int i = 0; i < size; i++) {
        printf("%.2f ", ptr_array[i]);
    }
    printf("\n");
    return 0;
}

int main() {
    setlocale(LC_ALL, "RUS");

    // Шаг 1: Объявить указатель на одномерный динамический массив
    double *ptr_array = NULL;
    double *processed_array = NULL;
    int size;

    // Шаг 2: Ввод размера массива с клавиатуры
    printf("Введите количество элементов массива: ");
    if (scanf("%d", &size) != 1 || size <= 0) {
        puts("Некорректный размер массива");
        return -1;
    }

    // Шаг 3: Выделение памяти
    ptr_array = (double*)malloc(size * sizeof(double));
    if (ptr_array == NULL) {
        puts("Error");
        return -1;
    }

    // Шаг 4: Заполнение массива
    full_elements(ptr_array, size);

    printf("Исходный массив:\n");
    put_elements(ptr_array, size);

    // Шаг 5: Обработка
    processed_array = calc_elements(ptr_array, size);

    printf("Результат преобразования (среднее между min и max):\n");
    if (processed_array != NULL) {
        put_elements(processed_array, 1); // Выводим 1 элемент, так как результат один
    }

    // Шаг 10: Удаление динамических массивов
    free(ptr_array);
    free(processed_array);

    return 0;
}



