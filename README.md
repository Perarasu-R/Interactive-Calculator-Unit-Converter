# PROJECT 01: Interactive Calculator & Unit Converter

def calculator():
    print("\n--- Arithmetic Calculator ---")
    a = float(input("Enter first number: "))
    b = float(input("Enter second number: "))

    print("\n1. Addition")
    print("2. Subtraction")
    print("3. Multiplication")
    print("4. Division")

    choice = input("Choose operation: ")

    if choice == "1":
        print("Result:", a + b)
    elif choice == "2":
        print("Result:", a - b)
    elif choice == "3":
        print("Result:", a * b)
    elif choice == "4":
        if b != 0:
            print("Result:", a / b)
        else:
            print("Cannot divide by zero!")
    else:
        print("Invalid choice")


def currency_converter():
    print("\n--- Currency Converter ---")
    print("1. INR to USD")
    print("2. USD to INR")
    print("3. INR to EUR")
    print("4. EUR to INR")

    choice = input("Choose conversion: ")
    amount = float(input("Enter amount: "))

    # Example rates; update using current exchange rates.
    if choice == "1":
        result = amount / 90
    elif choice == "2":
        result = amount * 90
    elif choice == "3":
        result = amount / 105
    elif choice == "4":
        result = amount * 105
    else:
        print("Invalid choice")
        return

    print("Converted amount:", round(result, 2))


def unit_converter():
    print("\n--- Unit Converter ---")
    print("1. Kilometers to Meters")
    print("2. Meters to Kilometers")
    print("3. Kilograms to Grams")
    print("4. Celsius to Fahrenheit")
    print("5. Fahrenheit to Celsius")

    choice = input("Choose conversion: ")
    value = float(input("Enter value: "))

    if choice == "1":
        result = value * 1000
    elif choice == "2":
        result = value / 1000
    elif choice == "3":
        result = value * 1000
    elif choice == "4":
        result = (value * 9/5) + 32
    elif choice == "5":
        result = (value - 32) * 5/9
    else:
        print("Invalid choice")
        return

    print("Converted value:", round(result, 2))


while True:
    print("\n===== MAIN MENU =====")
    print("1. Calculator")
    print("2. Currency Converter")
    print("3. Unit Converter")
    print("4. Exit")

    choice = input("Enter your choice: ")

    try:
        if choice == "1":
            calculator()
        elif choice == "2":
            currency_converter()
        elif choice == "3":
            unit_converter()
        elif choice == "4":
            print("Thank you for using the program!")
            break
        else:
            print("Invalid choice")
    except ValueError:
        print("Please enter valid numbers.")
