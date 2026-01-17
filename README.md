#include <stdio.h>
int main() {
    int m[4][4]={{1,2,3,4},{5,6,7,8},{9,19,11,12},{13,14,15,16}};
    int girada[4][4];
    int filas,col,k;
    printf("Matriz original:\n");
    for(filas=0;filas<4;filas++){
        for(col=0;col<4;col++){
            printf("%d ",m[filas][col]);
        }
        printf("\n");
    }
    printf("Matriz girada a la izquierda:\n");
    k=3;
    for(filas=0;filas<4;filas++){
        for(col=0;col<4;col++){
            girada[filas][col]=m[col][k];
            printf("%d ",girada[filas][col]);
        }
        k--;
        printf("\n");
    }
    return 0;
}
