# Petrol-Management-System
# A simple python program that simulates a Petrol Pump Management System.
# Petrol Management System in Python

def petrol_management_system():
    print("\t===============================")
    print("\t * PETROL MANAGEMENT SYSTEM  *")
    print("\t===============================")
    print("\n")
    print("* ENTER 1 -> TO FILL PETROL")
    print("* ENTER 2 -> TO FILL DIESEL")
    print("* ENTER 3 -> TO FILL CNG GAS")
    print("* ENTER 4 -> TYRE INFLATOR")
    print("* ENTER 5 -> SERVICE")
    print("\n")
    choice = int(input("Enter your choice: "))
    if choice == 1:
        print("\n1 litre petrol = Rs 75.00")
        litres = int(input("How many litres you want? = "))
        bill = litres * 75
        print(f"Your Bill is = Rs. {bill}")
        payment()
    elif choice == 2:
        print("Price of Diesel = Rs 90.00 / litre")
        litres = int(input("How many litres of diesel you want? = "))
        bill = litres * 90
        print(f"Your Bill is = Rs. {bill}")
        payment()
    elif choice == 3:
        print("Price of CNG = Rs 70.00 / unit")
        units = int(input("How many units of CNG you want? = "))
        bill = units * 70
        print(f"Your Bill is = Rs. {bill}")
        payment()
    elif choice == 4:
        print("Price for air filling = Rs 30.00 / tyre")
        tyres = int(input("How many tyres to fill? = "))
        bill = tyres * 30
        print(f"Your Bill is = Rs. {bill}")
        payment()
    elif choice == 5:
        print("Price for service = Rs 100.00")
        bill = 100
        print(f"Your Bill is = Rs. {bill}")
        payment()
    else:
        print("Invalid choice! Please try again.")
def payment():
    print("\nHow would you like to pay?")
    print("* PRESS 1 for CASH")
    print("* PRESS 2 for CARD")
    mode = int(input("Enter your choice: "))
    if mode == 1:
        print("\n====================")
        print("Payment Recieved")
        print("THANKS FOR COMING-PLEASE VISIT US AGAIN")
    elif mode == 2:
        pin = input("Swipe your card\nENTER THE PIN: ")
        print("\n====================")
        print("Payment Successful")
        print("THANKS FOR COMING-PLEASE VISIT US AGAIN")
    else:
        print("Invalid payment option!")
petrol_management_system()


