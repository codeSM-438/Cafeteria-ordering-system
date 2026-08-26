# Cafeteria-ordering-system



#include <iostream>
using namespace std;

int main()
{
    int choice, qty;
    double price = 0, subtotal = 0;
    string name, isStudent;
    string studentNumber;

    cout << "Cafeteria System\n";
    cout << "Enter your name: ";
    cin >> name;
    cout << "Are you a student? (y/n): ";
    cin >> isStudent;

    if (isStudent == "y" || isStudent == "Y")
    {
        cout << "Enter student number: ";
        cin >> studentNumber;
    }

    // Menu
    cout << "\nMENU\n";
    cout << "1. Pap & Chakalaka - R25\n";
    cout << "2. Chicken & Rice - R45\n";
    cout << "3. Beef Stew & Bread - R50\n";
    cout << "4. Veg Curry - R35\n";
    cout << "5. Boerewors Roll - R30\n";
    cout << "6. Sandwich - R20\n";
    cout << "7. Cold Drink - R15\n";
    cout << "8. Juice - R12\n";

    // Order up to 3 items
    for (int i = 0; i < 3; i++)
    {
        cout << "\nEnter item number (0 to stop): ";
        cin >> choice;

        if (choice == 0)
            break;

        cout << "Enter quantity: ";
        cin >> qty;

        switch (choice)
        {
            case 1: price = 25; break;
            case 2: price = 45; break;
            case 3: price = 50; break;
            case 4: price = 35; break;
            case 5: price = 30; break;
            case 6: price = 20; break;
            case 7: price = 15; break;
            case 8: price = 12; break;

            default:
                cout << "Invalid item\n";
                continue; // skip to next loop
        }

        subtotal += price * qty;
    }

    if (subtotal == 0)
    {
        cout << "No order made.\n";
        return 0;
    }

    // Discount
    double discount = 0;
    if (isStudent == "y" || isStudent == "Y")
    {
        discount = subtotal * 0.10;
    }

    double afterDiscount = subtotal - discount;

    // VAT
    double vat = afterDiscount * 0.15;
    double total = afterDiscount + vat;

    // Receipt
    cout << "\n--- RECEIPT ---\n";
    cout << "Name: " << name << endl;

    if (isStudent == "y" || isStudent == "Y")
        cout << "Student No: " << studentNumber << endl;

    cout << "Subtotal: R" << subtotal << endl;
    cout << "Discount: R" << discount << endl;
    cout << "VAT: R" << vat << endl;
    cout << "Total: R" << total << endl;

    cout << "\nThank you!\n";

    return 0;
}
