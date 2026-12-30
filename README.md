# opp-mini-project-2


#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class Item {
private:
    string name, category;
    double price;
    int quantity;

public:
    Item() {
        name = "";
        category = "";
        price = 0;
        quantity = 0;
    }

    Item(string n, string c, double p, int q) {
        name = n;
        category = c;
        price = p;
        quantity = q;
    }

    string get_name() { return name; }
    string get_category() { return category; }
    double get_price() { return price; }
    int get_quantity() { return quantity; }

    void set_name(string n) { name = n; }
    void set_category(string c) { category = c; }
    void set_price(double p) { price = p; }
    void set_quantity(int q) { quantity = q; }
};

class Inventory {
private:
    Item items[50];
    int count;

public:
    Inventory() {
        count = 0;
    }

    void add_item(Item item) {
        if (count >= 50) {
            cout << "Inventory full" << endl;
            return;
        }

        items[count] = item;
        count++;

        cout << "Item added successfully!" << endl;
    }

    void list_items() {
        if (count == 0) {
            cout << "Inventory is empty." << endl;
            return;
        }

        cout << "\n----- INVENTORY LIST -----\n";

        for (int i = 0; i < count; i++) {
            cout << "\nName: " << items[i].get_name();
            cout << "\nCategory: " << items[i].get_category();
            cout << "\nPrice: Rs. " << items[i].get_price();
            cout << "\nQuantity: " << items[i].get_quantity() << endl;
        }
    }

    void edit_item(string name, double price, int quantity) {
        for (int i = 0; i < count; i++) {
            if (items[i].get_name() == name) {
                items[i].set_price(price);
                items[i].set_quantity(quantity);

                cout << "Item updated successfully!" << endl;
                return;
            }
        }

        cout << "Not found" << endl;
    }

    void delete_item(string name) {
        for (int i = 0; i < count; i++) {
            if (items[i].get_name() == name) {

                for (int j = i; j < count - 1; j++) {
                    items[j] = items[j + 1];
                }

                count--;
                cout << "Item deleted successfully!" << endl;
                return;
            }
        }

        cout << "Not found" << endl;
    }

    void save() {
        ofstream file("inventory.txt");

        if (!file.is_open()) {
            cout << "Unable to save inventory!" << endl;
            return;
        }

        for (int i = 0; i < count; i++) {
            file << items[i].get_name() << " "
                 << items[i].get_category() << " "
                 << items[i].get_price() << " "
                 << items[i].get_quantity() << endl;
        }

        file.close();
        cout << "Inventory saved successfully!" << endl;
    }

    void load() {
        ifstream file("inventory.txt");

        if (!file.is_open()) {
            count = 0;
            return;
        }

        count = 0;

        string name, category;
        double price;
        int quantity;

        while (count < 50 &&
               file >> name >> category >> price >> quantity) {

            items[count].set_name(name);
            items[count].set_category(category);
            items[count].set_price(price);
            items[count].set_quantity(quantity);

            count++;
        }

        file.close();
    }

    void low_stock_report() {
        if (count == 0) {
            cout << "Inventory is empty." << endl;
            return;
        }

        double total_value = 0;

        cout << "\n----- LOW STOCK REPORT -----\n";

        for (int i = 0; i < count; i++) {
            total_value += items[i].get_price()
                         * items[i].get_quantity();

            if (items[i].get_quantity() < 10) {
                cout << items[i].get_name()
                     << " - Quantity: "
                     << items[i].get_quantity() << endl;
            }
        }

        cout << "Total Stock Value: Rs. "
             << total_value << endl;
    }
};

int main() {
    Inventory inventory;

    inventory.load();

    int choice;

    do {
        cout << "\n===== HARDWARE INVENTORY =====\n";
        cout << "1. Add Item\n";
        cout << "2. List Items\n";
        cout << "3. Edit Item\n";
        cout << "4. Delete Item\n";
        cout << "5. Low Stock Report\n";
        cout << "6. Exit\n";

        cout << "Enter choice: ";
        cin >> choice;

        switch (choice) {

            case 1: {
                string name, category;
                double price;
                int quantity;

                cout << "Enter item name: ";
                cin >> name;

                cout << "Enter category: ";
                cin >> category;

                cout << "Enter price: ";
                cin >> price;

                cout << "Enter quantity: ";
                cin >> quantity;

                Item item(name, category, price, quantity);
                inventory.add_item(item);
                break;
            }

            case 2:
                inventory.list_items();
                break;

            case 3: {
                string name;
                double price;
                int quantity;

                cout << "Enter item name to edit: ";
                cin >> name;

                cout << "Enter new price: ";
                cin >> price;

                cout << "Enter new quantity: ";
                cin >> quantity;

                inventory.edit_item(name, price, quantity);
                break;
            }

            case 4: {
                string name;

                cout << "Enter item name to delete: ";
                cin >> name;

                inventory.delete_item(name);
                break;
            }

            case 5:
                inventory.low_stock_report();
                break;

            case 6:
                inventory.save();
                cout << "Exiting program..." << endl;
                break;

            default:
                cout << "Invalid choice!" << endl;
        }

    } while (choice != 6);

    return 0;
}
