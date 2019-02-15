# Table of Contents
0. [Format](#format)  
1. [US01.01.01](#US010101)
2. [US01.02.01](#US010201)
3. [US01.03.01](#US010301)
4. [US01.04.01](#US010401)
5. [US01.05.01](#US010501)
6. [US01.06.01](#US010601)
7. [US01.07.01](#US010701)
8. [US 02.01.01](#US020101)
9. [US 02.02.01](#US020201)
10. [US 02.03.01](#US020301)
11. [US 03.01.01](#US030101)
12. [US 03.02.01](#US030201)
## Format
| UseCaseName |-------   |
| ------: | :------ | 
| Participating Actors | ------ |
| Goal | ------ |
| Trigger | ------ |
| Precondition | ------ |
| Postcondition | ------ |
| Basic flow | ------ |
| Exceptions | ------ |
| Rationale | ------ |
| Story Point | ------ |
| Deliver Time | ------ |


## US01.01.01
| UseCaseName |AddBook   |
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Add a book to books with a clear, suitable description (at least title, author, and ISBN).|
| Trigger | Owner clicks on add book button |
| Precondition | Owner wants to add a book to books |
| Postcondition | Book is added to books |
| Basic flow | 1. Owner clicks add book button<br>2. Fill in title, author and ISBN<br>3. Book is added to books |
| Exceptions | 2.1 Owner enters invalid infos<br>2.2 System displays an error and prompts user to re-enter infos |
| Rationale | User can add a book to his collection. |
| Story Point | 1 |
| Deliver Time | Part 4 |

## US01.02.01
| UseCaseName |ViewBookDescription   |
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Get the book description by scanning it off the book (at least the ISBN).|
| Trigger | Owner clicks on view description button|
| Precondition | Owner wants to view description and the book has description |
| Postcondition | System prompts a window and show the description|
| Basic flow | 1. Owner clicks on view description button<br>2. System shows the description |
| Exceptions | |
| Rationale | User do not have to manually add information about the book. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US01.03.01
| UseCaseName |SetStatus|
| ------: | :------ | 
| Participating Actors | Owner/Borrower|
| Goal | User sets status of the book to one of: available, requested, accepted, or borrowed.|
| Trigger | User clicks on set status button|
| Precondition | User wants to set the status |
| Postcondition | The status of the book is changed|
| Basic flow | 1. User clicks on set status spinner view<br>2. System provides options for user to choose<br>3. User choose an option<br>4. User clicks set status button<br>5. The status of the book is changed |
| Exceptions |  |
| Rationale | user can know the status of a book. |
| Story Point | 1 |
| Deliver Time | Part 4 |


## US01.04.01
| UseCaseName |ViewBookList|
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Owner views a list of all his books, and their descriptions, statuses, and current borrowers|
| Trigger | Owner clicks on view book list button|
| Precondition | Owner have books |
| Postcondition | System show the list of books|
| Basic flow | 1. Owner clicks on view book list button<br>2. System jumps to a new activity showing the list of books|
| Exceptions |1.1 Owner doesn't have books<br>1.2 System shows a message "You don't have books" |
| Rationale | User wants to view all his books. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US01.05.01
| UseCaseName |ViewBookListFilteredByStatus|
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Owner views a list of all his books, filtered by status|
| Trigger | Owner clicks on status filter button|
| Precondition | Owner is viewing the list of books |
| Postcondition | System show the list of books filtered|
| Basic flow | 1. Owner clicks on filter spinner view<br>2. System provides options for user to choose<br>3. Owner chooses the option<br>4. Owner clicks on status filter button<br>5. System jumps to a new activity showing the list of books filtered|
| Exceptions |  |
| Rationale | User can obtain the status information faster |
| Story Point | 1 |
| Deliver Time | Part 4 |


## US01.06.01
| UseCaseName |EditBookDescription|
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Owner views and edits the description of his book|
| Trigger | Owner clicks on book item in the list|
| Precondition | Owner is viewing the list of books |
| Postcondition | The description of book is edited|
| Basic flow | 1. Owner clicks on book item in the list<br>2.System shows a new page showing the description of the book <br>3. Owner click on edit button<br>4. System shows a new page for editing the description <br>5. Owner edits the description and confirm<br>6. The description of the book is edited|
| Exceptions |5.1 Owner enters an invalid description<br>5.2 System displays an error and prompts user to re-enter infos|
| Rationale | Owner wants to modify the description. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US01.07.01
| UseCaseName |DeleteBook|
| ------: | :------ | 
| Participating Actors | Owner|
| Goal | Owner deletes his book|
| Trigger | Owner clicks on delete book button|
| Precondition | Owner is viewing the list of books |
| Postcondition | The book is deleted|
| Basic flow | 1. Owner clicks on book item in the list<br>2.System shows the page of the description of the book <br>3. Owner click on delete button<br>4. System prompts a warning to confirm <br>5. Owner confirms<br>6. The book is deleted|
| Exceptions ||
| Rationale | Owner can delete his book if the book is lost or the owner plans not to share the book. |
| Story Point | 1 |
| Deliver Time | Part 4 |


## US02.01.01
| UseCaseName |CreateProfile|
| ------: | :------ | 
| Participating Actors | Owner/Borrower|
| Goal | User creates a profile with a unique username and his contact information.|
| Trigger | User clicks on sign up button|
| Precondition | User in initial log in page |
| Postcondition | Profile created|
| Basic flow | 1. User clicks on sign up button<br>2.System shows the page for signing up <br>3. User enters unique username and contact information<br>4. System validates the information <br>5. Profile created|
| Exceptions |4.1 The username is already been used<br>4.2 System prompts user to re-enter a username|
| Rationale | User wants to upload his information, so that he can be found by others easily. |
| Story Point | 3 |
| Deliver Time | Part 4 |


## US02.02.01
| UseCaseName |EditContactInformation|
| ------: | :------ | 
| Participating Actors | Owner/Borrower|
| Goal | User edits the contact information in his profile|
| Trigger | User clicks on edit contact information button|
| Precondition | User in his profile page |
| Postcondition | contact information edited|
| Basic flow | 1. User clicks on edit contact information button<br>2.System shows the page for editing contact information <br>3. User enters new contact information<br>4. Contact information edited|
| Exceptions ||
| Rationale | User can change his profile information. |
| Story Point | 1 |
| Deliver Time | Part 4 |


## US02.03.01
| UseCaseName |ViewProfile|
| ------: | :------ | 
| Participating Actors | Owner/Borrower|
| Goal | User retrieves and shows the profile of a presented username|
| Trigger | User clicks on view profile button|
| Precondition | User knows the presented username |
| Postcondition | System shows the profile|
| Basic flow | 1. User clicks on view profile button<br>2.System shows the page for viewing other's profile <br>3. User enters a presented username<br>4. System shows the profile|
| Exceptions |3.1 User enters a username that not exists<br>3.2 System prompts user to re-enter a username |
| Rationale | User can find other users easily |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US03.01.01
| UseCaseName |SearchByKeywords|
| ------: | :------ | 
| Participating Actors |Borrower|
| Goal | To specify a set of keywords, and search for all books that are not currently accepted or borrowed whose description contains all the keywords.|
| Trigger | Borrower clicks on search button|
| Precondition | |
| Postcondition | System shows the filtered books|
| Basic flow | 1. User clicks on search button<br>2.System shows the page for searching books <br>3. User specifies keywords<br>4. System shows the filtered books|
| Exceptions ||
| Rationale | User can find the relevant book with ease. |
| Story Point | 4 |
| Deliver Time | Part 4 |


## US03.02.01
| UseCaseName |SearchByStatus|
| ------: | :------ | 
| Participating Actors |Borrower|
| Goal | To have search results to show each book not currently accepted or borrowed with its description, owner username, and status.|
| Trigger | Borrower clicks on search button|
| Precondition | |
| Postcondition | System shows the filtered books|
| Basic flow | 1. User clicks on search button<br>2.System shows the page for searching books <br>3. User specifies status<br>4. System shows the filtered books|
| Exceptions ||
| Rationale | User can know whether a book is available or not. |
| Story Point | 3 |
| Deliver Time | Part 4 |


