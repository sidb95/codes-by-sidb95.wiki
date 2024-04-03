/*
sidb95
3 Apr 2024
n_natural_numbers
*/

void nNaturals(int n) {
    if(n < 1) {
        printf("Error, not a natural number");
    }
    else if(n == 1) {
        printf(n);
    }
    else {
        printf(n);
        nNaturals(n-1);
    }
    return;
}