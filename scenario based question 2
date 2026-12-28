//An online store offers free standard shipping if a customer spends $50 or more. If they spend less, shipping costs $5. However, if the customer is a "VIP" member, they get free express shipping regardless of how much they spend.//

#include <stdio.h>

int main()
{
    float amount, charge;
    int vip;

    printf("Enter amount: ");
    scanf("%f", &amount);

    printf("Enter VIP status (1 or 0): ");
    scanf("%d", &vip);

    if (vip == 1)
        charge = 0;
    else if (amount >= 50)
        charge = 0;
    else
        charge = 5;

    printf("Shipping charge = %f", charge);

    return 0;
}
