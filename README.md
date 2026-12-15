



#include <stdio.h>
#include <stdlib.h>

// Шаг 4: Функция заполнения массива (адаптирована под вашу лаб. 13)
double* full_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return NULL;
    printf("Введите %d чисел:\n", size);
    for (int i = 0; i < size; i++) {
        scanf("%lf", &ptr_array[i]);
    }
    return ptr_array;
}

// Шаг 5: Функция обработки (из лаб. 13) - создает новый массив с результатом преобразования
// В вашем примере 1 результатом является среднее арифметическое (2.67).
// Создаем новый массив, где каждый элемент заменен на среднее (или можно записать одно значение)
double* calc_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return NULL;
    
    double *new_array = (double*)malloc(size * sizeof(double));
    if (new_array == NULL) {
        puts("error");
        return NULL;
    }

    // Находим среднее арифметическое (как в примере 1)
    double sum = 0.0;
    for (int i = 0; i < size; i++) {
        sum += ptr_array[i];
    }
    double average = sum / size;

    // Заполняем новый массив вычисленным значением (или можно записать average в каждый элемент)
    // Для демонстрации "нового массива, содержащего результат преобразования":
    for (int i = 0; i < size; i++) {
        new_array[i] = average; 
    }

    return new_array;
}

// Шаг 6: Функция вывода элементов массива
int put_elements(double *ptr_array, int size) {
    if (ptr_array == NULL) return -1;
    for (int i = 0; i < size; i++) {
        printf("%.0lf ", ptr_array[i]); // Вывод без дробной части для исходных чисел
    }
    printf("\n");
    return 0;
}

int main() {
    // Шаг 1: Указатель на одномерный динамический массив
    double *ptr_array = NULL;
    double *result_array = NULL;
    int n;

    // Шаг 2: Ввод размера массива
    printf("Введите n: ");
    if (scanf("%d", &n) != 1 || n <= 0) {
        puts("Ошибка ввода размера");
        return -1;
    }

    // Шаг 3: Выделение памяти под массив
    ptr_array = (double*)malloc(n * sizeof(double));
    if (ptr_array == NULL) {
        puts("error");
        return -1;
    }

    // Шаг 4: Заполнение массива (Пример 1: 3 8 1 5 2 9 4)
    full_elements(ptr_array, n);

    // Вывод исходного массива (для проверки)
    printf("\nИсходный массив: ");
    put_elements(ptr_array, n);

    // Шаг 5: Обработка и формирование нового массива
    result_array = calc_elements(ptr_array, n);
    if (result_array == NULL) {
        free(ptr_array);
        return -1;
    }

    // Шаг 6: Вывод результата (как в Примере 1: Среднее: 2.67)
    // Так как мы записали среднее в массив, берем первый элемент
    printf("Среднее: %.2lf\n", result_array[0]);

    // Шаг 10: Освобождение динамической памяти
    free(ptr_array);
    free(result_array);
    
    ptr_array = NULL;
    result_array = NULL;

    return 0;
}
