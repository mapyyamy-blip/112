#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define FILE_NAME "expenses.txt"

// Function prototypes
void addExpense();
void viewExpenses();
void totalExpenses();
int isEmptyString(char *str);
void clearInput();

// Main program menu
int main() {
    int choice;

    do {
        printf("\n==============================\n");
        printf("         EXPENSE TRACKER      \n");
        printf("==============================\n");
        printf("1. Add Expense\n");
        printf("2. View All Expenses\n");
        printf("3. Total Expenses\n");
        printf("4. Exit\n");
        printf("Enter choice: ");
        scanf("%d", &choice);
        clearInput(); // Prevent input issues

        switch (choice) {
            case 1:
                addExpense();
                break;
            case 2:
                viewExpenses();
                break;
            case 3:
                totalExpenses();
                break;
            case 4:
                printf("Exiting program...\n");
                break;
            default:
                printf("Invalid choice! Please try again.\n");
        }

    } while (choice != 4);

    return 0;
}

// Function to check empty input
int isEmptyString(char *str) {
    return (str[0] == '\0' || str[0] == '\n');
}

// Clear leftover input
void clearInput() {
    int c;
    while ((c = getchar()) != '\n' && c != EOF) {}
}

// Add expense function
void addExpense() {
    char item[50], category[30];
    float amount;

    printf("\n--- Add Expense ---\n");

    // Item name validation
    do {
        printf("Enter item name: ");
        fgets(item, sizeof(item), stdin);
        item[strcspn(item, "\n")] = 0;
        if (isEmptyString(item)) {
            printf("Item name cannot be empty!\n");
        }
    } while (isEmptyString(item));

    // Amount Validation
    do {
        printf("Enter amount: ");
        if (scanf("%f", &amount) != 1 || amount <= 0) {
            printf("Invalid amount! Enter a positive number.\n");
            clearInput();
            amount = -1;
        }
    } while (amount <= 0);
    clearInput();

    // Category validation
    do {
        printf("Enter category: ");
        fgets(category, sizeof(category), stdin);
        category[strcspn(category, "\n")] = 0;
        if (isEmptyString(category)) {
            printf("Category cannot be empty!\n");
        }
    } while (isEmptyString(category));

    // Save to file (append)
    FILE *fp = fopen(FILE_NAME, "a");
    if (fp == NULL) {
        printf("Error opening file.\n");
        return;
    }

    fprintf(fp, "%s %.2f %s\n", item, amount, category);
    fclose(fp);

    printf("Expense added successfully!\n");
}

// View all expenses
void viewExpenses() {
    FILE *fp = fopen(FILE_NAME, "r");
    if (fp == NULL) {
        printf("No expense file found! Add an expense first.\n");
        return;
    }

    char item[50], category[30];
    float amount;
    int record = 0;

    printf("\n-----------------------------------------\n");
    printf("               ALL EXPENSES\n");
    printf("-----------------------------------------\n");
    printf("%-20s %-10s %-10s\n", "Item", "Amount", "Category");
    printf("-----------------------------------------\n");

    while (fscanf(fp, "%s %f %s", item, &amount, category) != EOF) {
        printf("%-20s %-10.2f %-10s\n", item, amount, category);
        record = 1;
    }

    if (!record) {
        printf("No records found!\n");
    }

    fclose(fp);
}

// Calculate total expenses
void totalExpenses() {
    FILE *fp = fopen(FILE_NAME, "r");
    if (fp == NULL) {
        printf("No expense file found! Add an expense first.\n");
        return;
    }

    float amount, total = 0;
    char item[50], category[30];

    while (fscanf(fp, "%s %f %s", item, &amount, category) != EOF) {
        total += amount;
    }

    fclose(fp);

    printf("\n============================\n");
    printf("   TOTAL EXPENSES: %.2f\n", total);
    printf("============================\n");
}
