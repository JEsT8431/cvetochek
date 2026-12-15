#include <stdio.h>
#include <stdlib.h>

// Шаг 4: Функция заполнения массива (реализация из лаб. 13)
double* full_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return NULL;
    printf("Введите %d элементов массива:\n", size);
    for (int i = 0; i < size; i++) {
        printf("Элемент [%d]: ", i);
        scanf("%lf", &ptr_array[i]);
    }
    return ptr_array;
}

// Шаг 5: Функция обработки элементов и создания нового массива (вариант из лаб. 13)
double* calc_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return NULL;
    double *new_array = (double*)malloc(size * sizeof(double));
    if (new_array == NULL) {
        puts("error");
        return NULL;
    }
    for (int i = 0; i < size; i++) {
        // Пример преобразования: возведение в квадрат (замените на свой вариант)
        new_array[i] = ptr_array[i] * ptr_array[i]; 
    }
    return new_array;
}

// Шаг 6: Функция вывода элементов массива на экран
int put_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return -1;
    for (int i = 0; i < size; i++) {
        printf("%.2lf ", ptr_array[i]);
    }
    printf("\n");
    return 0;
}

// Шаг 8: Функция из ДЗ к лаб. 14 (пример: поиск суммы/среднего)
double additional_func_lab14(double *ptr_array, int size) {
    double sum = 0.0;
    for (int i = 0; i < size; i++) {
        sum += ptr_array[i];
    }
    return sum;
}

int main() {
    // Шаг 1: Объявите указатель на одномерный динамический массив
    double *ptr_array = NULL;
    double *result_array = NULL;
    int size;

    // Шаг 2: Организуйте ввод размера массива с клавиатуры
    printf("Введите размер массива: ");
    if (scanf("%d", &size) != 1 || size <= 0) {
        puts("Некорректный размер массива");
        return -1;
    }

    // Шаг 3: Выделите память под массив с помощью malloc
    ptr_array = (double*)malloc(size * sizeof(double));
    if (ptr_array == NULL) {
        puts("error");
        return -1;
    }

    // Шаг 4: Заполните массив значениями
    full_elements(ptr_array, size);

    // Шаг 5: Выполните преобразование и сформируйте новый массив
    result_array = calc_elements(ptr_array, size);
    if (result_array == NULL) {
        free(ptr_array); // Освобождаем первый массив перед выходом
        return -1;
    }

    // Шаг 6: Выведите исходный массив
    printf("\nИсходный массив:\n");
    put_elements(ptr_array, size);

    // Шаг 6 (продолжение): Выведите преобразованный массив
    printf("Преобразованный массив:\n");
    put_elements(result_array, size);

    // Шаг 8: Вызов функции из лаб. 14
    double sum = additional_func_lab14(result_array, size);
    printf("\nСумма элементов нового массива: %.2lf\n", sum);

    // Шаг 10: Удалите динамические массивы с помощью функции free()
    free(ptr_array);
    free(result_array);
    
    // Обнуление указателей (хорошая практика)
    ptr_array = NULL;
    result_array = NULL;

    return 0;
}
