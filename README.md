#include <stdio.h>
#include <math.h>

double f(double x) {
    return x * x * x + 3 * x * x - 3 * sin(x);
}

int main() {
    double a = 0.0;
    double b = 2.0;
    double h, x, y;
    
    double min_y = 0, max_y = 0;
    double min_x = 0, max_x = 0;
    int is_first = 1;

    printf("Введите шаг h: ");
    scanf("%lf", &h);

    if (h <= 0) {
        printf("Ошибка: шаг должен быть положительным.\n");
        return 1;
    }

    printf("\n   x          y\n");
    printf("---------------------\n");

    for (x = a; x <= b + h / 2.0; x += h) {
        if (x > b + h / 2.0) break;
        
        y = f(x);

        printf("%6.2lf     %6.4lf\n", x, y);

        if (is_first) {
            min_y = y; max_y = y;
            min_x = x; max_x = x;
            is_first = 0;
        } else {
            if (y < min_y) {
                min_y = y;
                min_x = x;
            }
            if (y > max_y) {
                max_y = y;
                max_x = x;
            }
        }
    }

    printf("\nМинимум:  y = %.4lf при x = %.4lf\n", min_y, min_x);
    printf("Максимум: y = %.4lf при x = %.4lf\n", max_y, max_x);

    return 0;
}
