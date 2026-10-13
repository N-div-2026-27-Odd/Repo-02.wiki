#include <stdio.h>
int main() {
    int a[3][3];
    int i, j;

    printf("Enter 9 elements for 3x3 matrix:\n");
    for(i=0; i<3; i++) {
        for(j=0; j<3; j++) {
            printf("Enter a[%d][%d]: ", i, j);
            scanf("%d", &a[i][j]);
        }
    }

    printf("\nMatrix is 3 Row 3 Column:\n");
    for(i=0; i<3; i++) {
        for(j=0; j<3; j++) {
            printf("%d\t", a[i][j]);
        }
        printf("\n");
    }
    return 0;
}