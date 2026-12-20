
## Exercício 1




```c
#include <stdio.h>

int main (void) {
    int a, b;
    int* p;

    printf("Digite a e b: ");
    scanf("%d %d", &a, &b);

    printf("a = %d, b = %d\n", a, b);

    if (a >= b) {
        p = &a;
    } else {
        p = &b;
    }

    *p = *p - 50;

    printf("a = %d, b = %d\n", a, b);

    return 0;
}




## Exercício 2

```c
#include <stdio.h>

void compra (int* conta, int valor) {
    *conta = *conta - valor;
}

int main (void) {
    int conta1, conta2;

    printf("Saldo da conta 1: ");
    scanf("%d", &conta1);
    printf("Saldo da conta 2: ");
    scanf("%d", &conta2);

    if (conta1 >= conta2) {
        compra(&conta1, 500);
    } else {
        compra(&conta2, 500);
    }

    printf("Conta 1: %d\n", conta1);
    printf("Conta 2: %d\n", conta2);

    return 0;
}
```





## Exercício 3


```c
#include <stdio.h>

void compra (int* conta, int valor) {
    *conta = *conta - valor;
}

int main (void) {
    int compras[] = { 100, 50, 80, 30, 20 };
    int n = sizeof(compras) / sizeof(compras[0]);
    int conta1, conta2;
    int i;

    printf("Saldo da conta 1: ");
    scanf("%d", &conta1);
    printf("Saldo da conta 2: ");
    scanf("%d", &conta2);

    for (i = 0; i < n; i++) {
        if (conta1 >= conta2) {
            compra(&conta1, compras[i]);
        } else {
            compra(&conta2, compras[i]);
        }
        printf("Compra %d (R$ %d) -> Conta 1: %d | Conta 2: %d\n",
               i + 1, compras[i], conta1, conta2);
    }

    return 0;
}
```



## Exercício 4

```c
#include <stdio.h>

void troca (int* p1, int* p2) {
    int aux = *p1;
    *p1 = *p2;
    *p2 = aux;
}

int main (void) {
    int x = 10, y = 20;

    troca(&x, &y);
    printf("%d %d\n", x, y);    // 20 10

    return 0;
}
```
