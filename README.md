int main(void)
{
    setlocale(LC_ALL, ".UTF8");

    FILE* in;
    FILE* out;

    float a;
    float sum = 0.0f;
    int n = 0;

    char line[256];

    in = fopen("temp.txt", "rt");
    if (in == NULL) {
        printf("Ошибка открытия файла\n");
        return 0;
    }

    while (fscanf(in, "%f", &a) == 1) {
        sum += a;
        n++;
    }

    fclose(in);

    if (n > 0) {
        printf("Среднее арифметическое: %.2f\n", sum / n);
    }
    else {
        printf("В файле нет чисел или файл пуст.\n");
    }

    in = fopen("temp.txt", "rt");
    if (in == NULL) {
        printf("Ошибка открытия файла\n");
        return 0;
    }
