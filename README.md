#include <stdio.h>
#include <stdlib.h>

int main()
{
    int Ans;
    int x;
    int y;
    int opc;

    printf("Calculadora de Carlos Gonzalez ft Con\n");
    
    printf("\nPara realizar una suma presione 1\n");
    printf("Para realizar una resta presione 2\n");
    printf("Para multiplicar presione 3\n");
    printf("Para dividir presione 4\n");
    printf("Presione 0 para apagar\n");

    printf("\nInserte el valor de x: ");
    scanf("%d", &x);

    printf("Inserte el valor de y: ");
    scanf("%d", &y);

    printf("\nSeleccione la opción: ");
    scanf("%d", &opc);

    if (opc == 1)
    {
        Ans = x + y;
        printf("\nLa suma es: %d\n", Ans);
    }
    else if (opc == 2)
    {
        Ans = x - y;
        printf("\nLa resta es: %d\n", Ans);
    }
    else if (opc == 3)
    {
        Ans = x * y;
        printf("\nLa multiplicación es: %d\n", Ans);
    }
    else if (opc == 4)
    {
        if (y == 0)
            printf("\nError: no se puede dividir entre 0.\n");
        else {
            Ans = x / y;
            printf("\nLa división es: %d\n", Ans);
        }
    }
    else if (opc == 0)
    {
        printf("\nCalculadora apagada.\n");
    }
    else
    {
        printf("\nOpción inválida.\n");
    }

    return 0;
}
