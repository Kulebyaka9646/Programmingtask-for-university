
Лабораторная работа №2
Структуры

Задача 1: Создайте структуру, одно из полей которой является указателем на функцию. Вызовите эту функцию через имя переменной структуры и поле указателя на функцию.

Список идентификаторов 1:

| Имя        | Тип            | Описание                                          |
| ---------- | -------------- | ------------------------------------------------- |
| privet     | void (*)(void) | Функция, выводящая «Hello world» в консоль        |
| TaskOne    | typedef struct | Тип структуры с полем-указателем на функцию       |
| privet_fun | void (*)(void) | Поле структуры — указатель на функцию             |
| world      | TaskOne        | Переменная структуры, хранит адрес функции privet |
| main       | int (*)(void)  | Точка входа в программу                           |

Код программы 1:
```c
#include <stdio.h>

  

void privet() { //создал функцию

    printf("Hello world");

}

  

typedef struct { //это структура с указателем на функцию

    void (*privet_fun)();//это поле

} TaskOne;

  
  

int main() {    

    TaskOne world;//это переменная типа структуры

  

    world.privet_fun = &privet;//Записал в поле адрес функции

    //& - присваивает адрес функции, а не вызывает её

  

    world.privet_fun();//разыменовали указатель и перешли по адресу

  

    return 0;

}
```

Результат работы программы 1:
![](images/lab2_1.png)

Задача 2: Реализуйте структуру для вектора в 3D пространстве и добавьте следующие функции: • Скалярное умножение векторов;  Векторное произведение;  Модуль вектора;  Распечатка вектора. В структуре также должно быть поле для хранения имени вектора.

Список идентификаторов 2:

| Имя           | Тип                           | Описание                                                 |
| ------------- | ----------------------------- | -------------------------------------------------------- |
| Vector3D      | typedef struct                | Тип структуры вектора (имя и три координаты)             |
| name          | char[32]                      | Поле структуры — имя вектора                             |
| x, y, z       | double                        | Поля структуры — координаты вектора по осям              |
| dot_product   | double (Vector3D, Vector3D)   | Функция вычисления скалярного произведения двух векторов |
| cross_product | Vector3D (Vector3D, Vector3D) | Функция вычисления векторного произведения двух векторов |
| vector_length | double (Vector3D)             | Функция вычисления модуля (длины) вектора                |
| print_vector  | void (Vector3D)               | Функция вывода вектора на экран                          |
| a             | Vector3D                      | Первый вектор, инициализирован как {"a", 1.0, 2.0, 3.0}  |
| b             | Vector3D                      | Второй вектор, инициализирован как {"b", 4.0, 5.0, 6.0}  |
| c             | Vector3D                      | Вектор — результат векторного произведения a × b         |
| r             | Vector3D                      | Локальная переменная в функции print_vector              |

Код программы 2:
```c
#include <stdio.h>

#include <math.h>

  

typedef struct {

    char name[32];

    double x, y, z;

} Vector3D;

  

double dot_product(Vector3D a, Vector3D b) {

    return a.x * b.x + a.y * b.y + a.z * b.z;

}

  

Vector3D cross_product(Vector3D a, Vector3D b) {

    Vector3D c;

    snprintf(c.name, sizeof(c.name), "%s x %s", a.name, b.name);

    c.x = a.y * b.z - a.z * b.y;

    c.y = a.z * b.x - a.x * b.z;

    c.z = a.x * b.y - a.y * b.x;

    return c;

}

  

double vector_length(Vector3D v) {

    return sqrt(v.x * v.x + v.y * v.y + v.z * v.z);

}

  

void print_vector(Vector3D r) {

    printf("%s = (%.2f, %.2f, %.2f)\n", r.name, r.x, r.y, r.z);

}

  

int main() {

    Vector3D a = {"a", 1.0, 2.0, 3.0};

    Vector3D b = {"b", 4.0, 5.0, 6.0};

  

    print_vector(a);

    print_vector(b);

  

    printf("scalar product a and b = %.2f\n", dot_product(a, b));

  

    Vector3D c = cross_product(a, b);

    print_vector(c);

  

    printf("|c| = %.3f\n", vector_length(c));

  

    return 0;

}
```

Результат работы программы 2:
![](images/lab2_2.png)

Задача 3: Используя структуру для представления комплексного числа, вычислите комплексную экспоненту 𝑒 𝑧 для числа 𝑧 ∈ ℂ.

Математическая модель 3:
![](images/lab2_3math.png)

Список идентификаторов 3:

| Имя                | Тип                        | Описание                                                                        |
| ------------------ | -------------------------- | ------------------------------------------------------------------------------- |
| Complex            | typedef struct             | Тип комплексного числа (действительная и мнимая части)                          |
| real               | double                     | Поле структуры — действительная часть комплексного числа                        |
| image              | double                     | Поле структуры — мнимая часть комплексного числа                                |
| complex_add        | Complex (Complex, Complex) | Функция сложения двух комплексных чисел                                         |
| complex_mul        | Complex (Complex, Complex) | Функция умножения двух комплексных чисел                                        |
| complex_mul_scalar | Complex (Complex, double)  | Функция умножения комплексного числа на вещественный скаляр                     |
| complex_exp        | Complex (Complex, int)     | Функция вычисления комплексной экспоненты по ряду Тейлора                       |
| z1, z2             | Complex                    | Параметры функций сложения и умножения                                          |
| result             | Complex                    | Локальная переменная — результат арифметической операции                        |
| sum                | Complex                    | Накопительная сумма ряда в функции complex_exp, инициализируется как {1.0, 0.0} |
| term               | Complex                    | Текущий член ряда в функции complex_exp, инициализируется как {1.0, 0.0}        |
| i                  | int                        | Счётчик цикла в функции complex_exp                                             |
| z                  | Complex                    | Аргумент экспоненты в функции main, инициализирован как {0.0, 3.14159}          |
| r                  | Complex                    | Результат вычисления complex_exp в функции main                                 |

Код программы 3:
```c
#include <stdio.h>

#include <math.h>

  

typedef struct {

    double real, image;

} Complex;

  

// Формула: (a1+a2) + (b1+b2)i

Complex complex_add(Complex z1, Complex z2) {

    Complex result;

    result.real = z1.real + z2.real;//действительные части

    result.image = z1.image + z2.image;//Мнимые части

  

    return result;

}

  

// Формула: (a1*a2 - b1*b2) + (a1*b2 + a2*b1)i

Complex complex_mul(Complex z1, Complex z2) {

    Complex result;

    result.real = z1.real * z2.real - z1.image * z2.image;

    result.image = z1.real * z2.image + z2.real * z1.image;

  

    return result;

}

  

//Complex complex_div_scalar(Complex z, double scalar){

    //Complex result;

    //result.real = z.real / scalar;

    //result.image = z.image / scalar;

    //return result;

//}

  

// Формула: λ*z = λ*a + λ*b*i

Complex complex_mul_scalar(Complex z, double scalar){

    Complex result;

    result.real = z.real * scalar;

    result.image = z.image * scalar;

    return result;

}

  

Complex complex_exp(Complex z, int n) {

    Complex sum = {1.0, 0.0};//накапливаемая сумма

    Complex term = {1.0, 0.0};//текущий член ряда

    for (int i = 1; i <= n; i++) {

        term = complex_mul(term, z);

        term = complex_mul_scalar(term, 1.0 / i); //при делении просто i

        sum = complex_add(sum, term);

    }

  

    return sum;

}

  

int main() {

    Complex z = {0.0, 3.14159};//тест, по формуле Эйлера должно быть -1

    Complex r = complex_exp(z, 20);

  

    printf("e^z = %.4f + %.4fi\n", r.real, r.image);

  

    return 0;

}
```

Результат работы программы 3:
![](images/lab2_3.png)

Задача 4: Используя битовые поля в структуре C, создайте структуру для хранения даты (например, даты рождения).

Список идентификаторов 4:

| Имя   | Тип               | Описание                                            |
| ----- | ----------------- | --------------------------------------------------- |
| Date  | typedef struct    | Тип структуры даты, использующей битовые поля       |
| day   | unsigned int : 5  | Поле структуры — день месяца (5 бит, диапазон 0–31) |
| month | unsigned int : 4  | Поле структуры — месяц (4 бита, диапазон 0–15)      |
| year  | unsigned int : 12 | Поле структуры — год (12 бит, диапазон 0–4095)      |
| d     | Date              | Переменная даты, инициализирована как {29, 2, 2000} |
Код программы 4:
```c
#include <stdio.h>

  

typedef struct  {

    unsigned int day   : 5; //поле day занимает 5 бит, тк в месяце 30-31 день, то есть 2^5

    unsigned int month : 4;//месяцев 12 следовательно 4 бита

    unsigned int year  : 12;//по такой же схеме 12 битов, только здесь есть смысл увеличивать

} Date; //unsigned - без знака, то есть мы берём ток + числа

  

int main() {

    Date d = {29, 2, 2000};

  

    printf("%02u.%02u.%04u\n", d.day, d.month, d.year);

    //0 - заглушка, 2 - минимальная щирина поля, u - тип

    printf("sizeof(Date) = %zu bytes", sizeof(Date));

    //%zu тк sizeof возвращает тип size_t и тип unsigned

  

    return 0;

}
```

Результаты работы программы 4:
![](images/lab2_4.png)

Задача 5: Реализуйте структуру и функции для создания и наполнения двусвязного списка, а также функции для его обхода и распечатки: • Прямой обход списка с выводом значений; • Обратный обход списка с выводом значений. Это сложная задача - код нужно написать в общем виде, используя указатели void * на произвольные данные, хранимые в узлах списка.

Список идентификаторов 5:

| Имя                 | Тип                 | Описание                                                            |
| ------------------- | ------------------- | ------------------------------------------------------------------- |
| Node                | typedef struct      | Тип узла двусвязного списка                                         |
| data                | void*               | Поле узла — указатель на произвольные данные                        |
| prev                | struct Node*        | Поле узла — указатель на предыдущий узел списка                     |
| next                | struct Node*        | Поле узла — указатель на следующий узел списка                      |
| List                | typedef struct      | Тип обёртки над двусвязным списком                                  |
| head                | Node*               | Поле структуры списка — указатель на первый узел                    |
| tail                | Node*               | Поле структуры списка — указатель на последний узел                 |
| push_back           | void (List*, void*) | Функция добавления нового узла в конец списка                       |
| print_list          | void (List*)        | Функция прямого обхода списка и вывода значений                     |
| print_list_backward | void (List*)        | Функция обратного обхода списка и вывода значений                   |
| list                | List*               | Параметр функций — указатель на структуру списка                    |
| value               | void*               | Параметр функции push_back — указатель на добавляемые данные        |
| n                   | Node*               | Локальная переменная — указатель на новый узел в функции push_back  |
| current             | Node*               | Счётчик цикла в функциях обхода списка                              |
| lst                 | List                | Переменная списка в функции main, инициализирована как {NULL, NULL} |
| a, b, c             | int                 | Целочисленные данные, хранимые в узлах списка                       |
Код программы 5:
```c
#include <stdio.h>

#include <stdlib.h>

  

typedef struct Node { //один узел

    int data;

    struct Node *prev; //Пишем полностью тк структура node появится только после }

    struct Node *next;

} Node;

  

typedef struct { //обёртка над списком

    Node *head; //указатель на первый узел

    Node *tail; //указатель на последний узел

} List;

  

void push_back(List *list, int value) {

    Node *n = malloc(sizeof(Node)); //сохраняем адрес выделеннйо памяти в указатель

    n->data = value; //тоже самое что (*n).data

    n->next = NULL;

    n->prev = list->tail;

  

    if (list->tail) //если список не пустой

        list->tail->next = n; //старый хвост ссылается на новый узел

    else //если пустой

        list->head = n; //новый узел становится и головой

  

    list->tail = n;//новый узел - новый хвост

}

  

void print_list(List *list) {

    for (Node *current = list->head; current; current = current->next) {

        printf("%d ", current->data); //пока current не NULL переходим к следующему узлу

    }

}

  

void print_list_backward(List *list) {

    for (Node *current = list->tail; current; current = current->prev) {

        printf("%d ", current->data); //тоже самое только в другую сторону

    }

}

  

int main() {

    List lst = {NULL, NULL}; //создали пустой список

    push_back(&lst, 1); //добавили 1

    push_back(&lst, 2); //доб 2

    push_back(&lst, 3); // 3

    //передаём именно адрес списка &lst тк пушбэку нужно менять поля head и tail

    //внутри структуры, иначе они потеряются

  

    print_list(&lst); //вывод: 1 2 3

    print_list_backward(&lst); // 3 2 1

    return 0;

}
```

Результаты работы программы 5:
![](images/lab2_5.png)



Выполнил студент ИИТТО 1 курса группы ПОО Кулешов Данила