# mes-projets-c

#include <stdio.h>

int main() {
    float nombre1, nombre2, resultat;
    char operation;

    printf("===== CALCULATRICE EN C =====\n\n");
    
    printf("Entrez le premier nombre : ");
    scanf("%f", &nombre1);
    
    printf("Entrez l'operation + - * / : ");
    scanf(" %c", &operation);
    
    printf("Entrez le deuxieme nombre : ");
    scanf("%f", &nombre2);

    if (operation == '+') {
        resultat = nombre1 + nombre2;
    } 
    else if (operation == '-') {
        resultat = nombre1 - nombre2;
    }
    else if (operation == '*') {
        resultat = nombre1 * nombre2;
    }
    else if (operation == '/') {
        if (nombre2 != 0) {
            resultat = nombre1 / nombre2;
        } else {
            printf("Erreur : Division par 0 impossible !\n");
            return 0;
        }
    }
    else {
        printf("Erreur : Operation non reconnue !\n");
        return 0;
    }

    printf("\nResultat : %.2f %c %.2f = %.2f\n", nombre1, operation, nombre2, resultat);

    return 0;
}