# 01122
```c
#include <stdio.h>
#include <ctype.h>
#include <locale.h>

int main() {
    setlocale(LC_CTYPE, "UTF-8");
    char str[256];

    printf("Введите строку: ");
    fgets(str, sizeof(str), stdin);

    int count = 0;
    int word_length = 0;
    int i = 0;

    while (str[i] != '\0') {
       
        if (str[i] != ' ' && str[i] != '\n' && str[i] != '.' && str[i] != ',' &&
            str[i] != '!' && str[i] != '?' && str[i] != ';' && str[i] != '\0') {
            word_length++;
        }
        else {
            if (word_length == 2) {
                count++;
            }
            word_length = 0;
        }
        i++;
    }
    if (word_length == 2) {
        count++;
    }

    printf("Количество двухбуквенных слов: %d\n", count);

    return 0;
}
```c
