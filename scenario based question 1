//When a customer deposits money at a bank counter, a function needs to update their original account balance directly in memory without returning a new copy.//

#include <stdio.h>

void deposit(float *b, float a)
{
    *b = *b + a;
}

int main()
{
    float balance, amount;

    printf("Enter balance: ");
    scanf("%f", &balance);

    printf("Enter deposit: ");
    scanf("%f", &amount);

    deposit(&balance, amount);

    printf("New balance = %f", balance);

    return 0;
}
