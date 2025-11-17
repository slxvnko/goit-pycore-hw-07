Address Book CLI Assistant

This project is a command-line assistant bot for managing an address book.
It allows you to store contacts, phone numbers, birthdays, and view upcoming birthday reminders.

The bot is fully object-oriented and uses the following classes:

Field – base class

Name, Phone, Birthday – field types

Record – stores a single contact

AddressBook – stores all records and provides search, delete, and birthday logic

The bot interacts with the user through text commands.

Features
Contacts Management

Add new contacts

Add multiple phone numbers

Change or remove phone numbers

Display all phones for a contact

View all contacts

Birthday Management

Add a birthday (DD.MM.YYYY)

View a contact's birthday

See upcoming birthdays for the next 7 days

Input Validation

Phone numbers must contain exactly 10 digits

Birthday must be in format DD.MM.YYYY

Commands
Command	Description
add [name] [phone]	Add a new contact or add a phone to existing one
change [name] [old_phone] [new_phone]	Replace phone number
phone [name]	Show all phone numbers for a contact
all	Show all contacts
add-birthday [name] [DD.MM.YYYY]	Set a birthday
show-birthday [name]	Show birthday
birthdays	Show birthdays in the next 7 days
hello	Shows greeting
close / exit	Exit the program
▶️ How to Run

Make sure you have Python 3.10+

Save the code into bot.py

Run:

python bot.py


You will see:

Welcome to the assistant bot!
Enter a command:

Example Usage
> add John 1234567890
Contact added.

> add-birthday John 15.02.1995
Birthday added.

> show-birthday John
15.02.1995

> change John 1234567890 5555555555
Phone updated.

> phone John
5555555555

> birthdays
No upcoming birthdays.

> all
Contact name: John, phones: 5555555555, birthday: 15.02.1995

📂 Project Structure (if using modules)
bot.py
address_book.py
handlers.py
README.md


If everything is merged into one file, you only need:

bot.py
README.md

Implementation Notes

Record stores one name, a list of phone numbers, and an optional birthday.

AddressBook inherits from UserDict, making it behave like a dictionary.

Birthday reminders use date logic to determine who has a birthday in the next 7 days.

Error-handling is implemented via the @input_error decorator for clean user messages.

Requirements

Python 3.10+

No external dependencies

Works on Windows / macOS / Linux

Future Improvements (optional)

Save contacts to disk (JSON, pickle, CSV)

Delete phone numbers command

Search contacts by partial name

Command autocompletion

Colored CLI output
