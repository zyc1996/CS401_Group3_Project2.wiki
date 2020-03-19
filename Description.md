# Project Overview

## State of System
Throughout our testing, we ran into many issues that we worked together to resolve. Examples of this included:
1. Discovering runtime exceptions, which we solved with try/catch exception handling.
2. Discovering null pointer exceptions, which we solved with null checking.
3. Display failing to update with new data under specific cases, such as when editing with entries on the right side of the GUI, which we solved by adding refresh checks to the main GUI.

We tested and resolved these as thoroughly as we could as they arose. To our knowledge, we haven't run into these again, but we cannot be sure of everything else.

Additionally, other aspects of the design/use-flow of the program are not ideal, such as the fact that editing an entry shows blank on each field, but in the use of our program that just means they will not be modified. In the case of something like this, again it is not ideal, but also not breaking either, just unintuitive. Given more time we would work to program more intuitive and easier ways to use the program.

## List of Classes
### Main:
- AddressBookApplication - Creates the GUI, which was built using Java Swing, and starts it with its init method.

### Data Classes:
- Name - A class to store a first name and a last name as strings.
- Address - A class to store a street, city, state, and zip code as strings and the zip code as an int.
- AddressEntry - A class that stores a Name and an Address with some additional information for phone number and email address.
- AddressBook - A class to store a collection of AddressEntry objects, along with specific methods to interact with the data of the address book and host it on our database. This class uses an ArrayList as the main data structure to store AddressEntry objects. Additionally, it also includes the functionality to interact with the database by opening remote connections, executing SQL code, and then closing the connection. Lastly, we have a linear searching algorithm to search through the list by last name. This was not the most efficient choice, but we made this change for ease of use and reliability.

### GUI Classes:
- AddressBookGui - Our main GUI that loads all the buttons and JList panels to view addresses. It also includes helper methods within the GUI to link data received from the dialogs to the AddressBook, to be manipulated in the database.
- AddressEntryRenderer - A custom renderer used by the AddressBookGui and other dialogs to display Address Entries.
- AddDialog - Dialog to add a new entry.
- EditDialog - Dialog to edit an entry.
- FindDialog - Dialog to find entries based on a search by last name.
- RemoveDialog - Dialog to find entries for removal.
- MatchingDialog - In-between dialog after remove to select from multiple matching entries which to remove.

### JUnit Testing Classes:
Data:
- NameTest
- AddressTest
- AddressEntryTest
- AddressBookTest

GUI:
- AddressBookGuiTest - Only the helper methods were tested, UI/ActionListener tests were not tested due to lack of a UI testing framework.

Dialogs were not tested for the same reason above.

## Our Scrum Board
![Our Scrum Board](https://imgur.com/5CYEAKM.png)
