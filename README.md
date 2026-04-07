# railway-reservation-system-cpp
"A Railway Reservation System in C++ using OOP concepts that allows users to book, cancel, and view train tickets. It manages passenger details, train schedules, and seat availability through classes and file handling, providing a simple console-based reservation experience."
#include <iostream>
#include <fstream>
#include <string>
#include <iomanip>
using namespace std;

class Reservation {
    int ticketNo;
    string passengerName;
    int trainNo;
    string trainName;
    string source;
    string destination;

public:
    void bookTicket() {
        cout << "\nEnter Ticket Number: ";
        cin >> ticketNo;
        cin.ignore();
        cout << "Enter Passenger Name: ";
        getline(cin, passengerName);
        cout << "Enter Train Number: ";
        cin >> trainNo;
        cin.ignore();
        cout << "Enter Train Name: ";
        getline(cin, trainName);
        cout << "Enter Source Station: ";
        getline(cin, source);
        cout << "Enter Destination Station: ";
        getline(cin, destination);

        ofstream fout("tickets.txt", ios::app);
        fout << ticketNo << "|" << passengerName << "|" << trainNo << "|" 
             << trainName << "|" << source << "|" << destination << endl;
        fout.close();

        cout << "\nTicket booked successfully!\n";
    }

    void viewTickets() {
        ifstream fin("tickets.txt");
        if (!fin) {
            cout << "\nNo tickets found!\n";
            return;
        }
        cout << "\n--- Booked Tickets ---\n";
        string line;
        while (getline(fin, line)) {
            cout << line << endl;
        }
        fin.close();
    }

    void cancelTicket() {
        int cancelNo;
        cout << "\nEnter Ticket Number to Cancel: ";
        cin >> cancelNo;

        ifstream fin("tickets.txt");
        ofstream fout("temp.txt");
        bool found = false;
        string line;

        while (getline(fin, line)) {
            int pos = line.find('|');
            int currentTicket = stoi(line.substr(0, pos));
            if (currentTicket == cancelNo) {
                found = true;
                cout << "\nTicket " << cancelNo << " cancelled successfully!\n";
                continue;
            }
            fout << line << endl;
        }

        fin.close();
        fout.close();

        remove("tickets.txt");
        rename("temp.txt", "tickets.txt");

        if (!found) {
            cout << "\nTicket not found!\n";
        }
    }
};

int main() {
    Reservation r;
    int choice;

    do {
        cout << "\n--- Railway Reservation System ---\n";
        cout << "1. Book Ticket\n";
        cout << "2. View Tickets\n";
        cout << "3. Cancel Ticket\n";
        cout << "4. Exit\n";
        cout << "Enter your choice: ";
        cin >> choice;

        switch (choice) {
            case 1: r.bookTicket(); break;
            case 2: r.viewTickets(); break;
            case 3: r.cancelTicket(); break;
            case 4: cout << "\nExiting...\n"; break;
            default: cout << "\nInvalid choice!\n";
        }
    } while (choice != 4);

    return 0;
}
