Section A
1. State of System: The program is completely functional. A menu is prompted on startup with 6 options: loading addresses from a file, adding a single entry, removing a single entry, searching all entries, listing all existing entries, and quitting the program. When loading addresses from a file, you are prompted for the path to the file and shown the entries that are added. When adding an entry, you are prompted for: first/last name, street, city, state, phone number, email, and zip code. When removing an entry, you are prompted for an index, and the entry of the index is removed. Users can find the index of their entry using the search functionality, which displays all entries in the system relating to their search query as well as their corresponding indexes. When listing all the entries, the first/last name, street, city, state, phone number, email, and zip code of each entry is displayed. Whenever any user input is collected, it is verified to ensure it is valid (ex. integers only for zip, letters only for name, all characters for email).

2. List of Classes:
 - AddressBookApplication: provides the interface/functions for the user to access/modify AddressBook
 - AddressBook: holds the individual's AddressEntries and provides the ability to add/remove/search/list. The collection of AddresEntries are stored used ArrayList. Add/remove/search operations are done in linear time.
 - AddressEntry: holds the information pertaining to a single entry (individual) in the AddressBook (first/last name, street, city, state, phone number, email, zip code)
 - Menu: provides the functions for prompting/receiving user inputs needed for AddressEntry
 - AddressBookApplicationTest: tests the AddressBookApplication class
 - AddressBookTest: tests the AddressBook class
 - AddressEntryTest: tests the AddressEntry class
 - MenuTest: tests the Menu class

Section B
1. [JavaDoc](https://kahomoon.github.io/Moon_AddressBook/)

Section C

![sadfasdf drawio](https://user-images.githubusercontent.com/24278303/155830261-98d2b9e2-a83b-4684-9652-8364d3452fa9.png)


Section D

[Output screenshots.docx](https://github.com/KahoMoon/Moon_AddressBook/files/8146007/Output.screenshots.docx)


Section E

![image](https://user-images.githubusercontent.com/24278303/155831480-bfdb9037-1130-49ae-bc77-20e7acf3ebeb.png)
![image](https://user-images.githubusercontent.com/24278303/155831490-69747b89-e1bc-41c8-a512-f6c2f3caeb03.png)
![image](https://user-images.githubusercontent.com/24278303/155831498-2a1afa7c-ed52-4e52-bfe2-6f1d4107ca36.png)
![image](https://user-images.githubusercontent.com/24278303/155831506-0004295d-99d6-4354-a1fa-d271dfd87d18.png)

Section F

[Youtube Video](https://youtu.be/Dx4TwvFQ8ys)

