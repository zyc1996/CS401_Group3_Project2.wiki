### Project Overview

## State of System
- Notes here

Include
- State of System (Details about what parts work, what parts don't, etc)
-- Updating an entry using the edit button will update on the left side, but not the right side for the "found" results
- List of Classes (Give their purpose, what they do, algorithm info and efficiency and explanation)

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
- AddressBookGuiTest
- AddDialogTest
- EditDialogTest
- FindDialogTest
- RemoveDialogTest
- MatchingDialogTest

![Our Scrum Board](https://imgur.com/5CYEAKM)
