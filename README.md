# coffee-shop

# This list stores all of the customers waiting in line

customerLine = []


# This lets the user add a customer to the end of the line

def addCustomer():

    customerName = input("\nEnter the customer's name:\n")

    customerLine.append(customerName)


# This serves the first customer that has been waiting the longest

def serveCustomer():

    if customerLine:

        servedName = customerLine.pop(0)

        print(f"\n{servedName} has been served.")

    else:

        print("\nThere are no customers waiting in line.")


# This displays everyone currently waiting in the line

def showLine():

    if customerLine

        print("\nCustomers currently waiting:\n")

        for person in customerLine:
            print(person)

    else:

        print("\nThe line is empty right now.")
