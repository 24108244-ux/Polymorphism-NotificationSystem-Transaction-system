Features

Notification System

Demonstrates sending notifications via multiple channels using polymorphism.

Channels included: Email, SMS, and WhatsApp.

Each notification type implements the same send() method differently.

Transaction System

Demonstrates processing different types of bank transactions using polymorphism.

Transaction types included: Deposit, Withdraw, and Transfer.

Each transaction type implements the same process() method differently.

Code Overview
Notifications Example
class Notification:
    def send(self, message):
        pass   

class EmailNotification(Notification):
    def send(self, message):
        print("Sending Email:", message)

class SMSNotification(Notification):
    def send(self, message):
        print("Sending SMS:", message)

class WhatsAppNotification(Notification):
    def send(self, message):
        print("Sending WhatsApp Message:", message)

notifications = [
    EmailNotification(),
    SMSNotification(),
    WhatsAppNotification()
]

for n in notifications:
    n.send("Your assignment has been submitted!")


Output:

Sending Email: Your assignment has been submitted!
Sending SMS: Your assignment has been submitted!
Sending WhatsApp Message: Your assignment has been submitted!

Transactions Example
class Transaction:
    def process(self, amount):
        pass   

class Deposit(Transaction):
    def process(self, amount):
        print("Depositing", amount, "into account")

class Withdraw(Transaction):
    def process(self, amount):
        print("Withdrawing", amount, "from account")

class Transfer(Transaction):
    def process(self, amount):
        print("Transferring", amount, "to another account")

transactions = [
    Deposit(),
    Withdraw(),
    Transfer()
]

for t in transactions:
    t.process(500)


Output:

Depositing 500 into account
Withdrawing 500 from account
Transferring 500 to another account



Observe how the same method behaves differently for different classes.

Key Concepts

Polymorphism: Allows objects of different classes to be treated as objects of a common superclass.

Method Overriding: Subclasses implement the same method differently to provide specific behavior.

Code Reusability: Reduces duplication and makes code easier to maintain.
