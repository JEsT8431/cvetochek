#include <stdio.h>
#include <math.h>

#define N 100

// Функция 8-го варианта: y = x^3 + 3x^2 - 3sin(x)
double f(double x) {
    return x * x * x + 3 * x * x - 3 * sin(x);
}

int main() {
    double A[N];
    
    // Интервал из 8-го варианта
    double a = 0.0; 
    double b = 2.0; 
    
    // Вычисляем шаг для 100 элементов
    double step = (b - a) / (N - 1);
    double x = a;

    // 1. Заполняем массив
    for (int i = 0; i < N; i++) {
        A[i] = f(x);
        x += step;
    }

    // Переменные для подсчета
    double sum_pos = 0.0;
    double sum_neg = 0.0;
    int count_pos = 0;
    int count_neg = 0;

    // 2. Обрабатываем массив
    for (int i = 0; i < N; i++) {
        if (A[i] > 0) {
            sum_pos += A[i];
            count_pos++;
        } else if (A[i] < 0) {
            sum_neg += A[i];
            count_neg++;
        }
    }

    // Вычисляем среднее значение
    double average_pos = 0.0;
    if (count_pos > 0) {
        average_pos = sum_pos / count_pos;
    }

    // 3. Выводим результаты в виде строки
    printf("Имя массива: A\n");
    printf("Накопленное значение (положительные): %.4lf\n", sum_pos);
    printf("Накопленное значение (отрицательные): %.4lf\n", sum_neg);
    printf("Число положительных элементов: %d\n", count_pos);
    printf("Число отрицательных элементов: %d\n", count_neg);
    
    // ВОТ ОНО - СРЕДНЕЕ ЗНАЧЕНИЕ
    printf("Среднее значение положительных: %.4lf\n", average_pos);

    return 0;
}
