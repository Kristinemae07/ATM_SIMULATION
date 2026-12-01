#include <iostream>
#include <cstdlib>

using namespace std;

int main() {

double balance = 5000.00, amount;

int choice;


while (true) {
system ( "cls"); 
cout << "ATM Simulation:" << endl;
cout << "1. Check Balance" << endl;
cout << "2. Deposit" << endl;
cout << "3. Withdraw" << endl;
cout << "4. Exit" << endl;
cout << "Enter the number (1-4) of your choice:" << endl;
cin >> choice;

if (choice == 1) {
cout << "Your Balance is:" << balance << endl;
}
else if (choice == 2) {
cout << "Enter the amount:" << endl;
cin >> amount;

balance += amount;
cout << "Deposit Successfully!" << endl;
cout << "New Balance:" << balance << endl;


}
else if (choice == 3) {
cout << "Enter the amount: " << endl;
cin >> amount;


if (amount <= balance) {

balance -= amount;
cout << "Withdrawal successful!" << endl;
cout << "New Balance:" << balance << endl;
}
else  {
cout << "Insufficient Balance!" << endl;
}

}
 else if (choice == 4) { 
cout << "Thank you for using ATM SIMULATION" << endl;
break; 

}
 else {
cout << "Invalid Input!" << endl;
}
system ("pause");

}

return 0;
}
