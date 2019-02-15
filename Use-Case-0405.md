# Table of Contents
0. [Format](#format)  
1. [US 04.01.01](#US040101)
2. [US 04.02.01](#US040201)
3. [US 04.03.01](#US040301)
4. [US 04.04.01](#US040401)
5. [US 05.01.01](#US050101)
6. [US 05.02.01](#US050201)
7. [US 05.03.01](#US050301)
8. [US 05.04.01](#US050401)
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


## US04.01.01
| UseCaseName |RequestBook  |
| ------: | :------ | 
| Participating Actors | Borrower, Owner|
| Goal | Borrower sends a request to an Owner for a book that is not currently accepted or borrowed. |
| Trigger | Borrower searches for a book |
| Precondition | Borrower is authenticated<br>System prompts for type of action |
| Postcondition | Owner is sent a book request<br>Pending book request is added to Borrower's list of requested books |
| Basic flow | 1. System prompts for book name<br>2. Borrower enters name of book<br>3. System shows list of book that matches the name entered<br>4. Borrower selects the desired book<br>5. System displays description of selected book<br>6. Borrower confirms that they want to request the selected book<br>7. Pending request is added to Borrower's list of requested books<br>8. Owner is sent a book request |
| Exceptions | 3. No matching books found<br>3.1 indicate that no books found<br>3.2 reprompt user for a different book name<br>6. Borrower does not want the selected book<br>6.1 System returns to the page displaying the list of matching books |
| Rationale | Borrower needs to send a request for a book. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US04.02.01
| UseCaseName |ViewSentRequests   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | Borrower sees a list of all the books they have requested, along with descriptions and owner names|
| Trigger | Borrower selects option to view requested books |
| Precondition | Borrower is authenticated<br>System prompts for type of action |
| Postcondition | System displays a list of all the books that the borrower has requested |
| Basic flow | 1. System displays a list of all the books that the borrower has requested  |
| Exceptions | 1. Borrower has not requested any books<br>2. System indicates that Borrower has no requested books |
| Rationale | Borrower wants to see all the books he have requested. |
| Story Point | 2 |
| Deliver Time | Part 4 |



## US04.03.01
| UseCaseName |RequestNotification   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Owner is shown a notification when one of their books is requested |
| Trigger | A Borrower requests one of the Owner's books |
| Precondition | Owner is authenticated |
| Postcondition | Owner is notified that one of their books has been requested  |
| Basic flow | 1. Owner is notified that one of their books has been requested |
| Exceptions |  |
| Rationale | Owner wants to be notified if his book is being requested. |
| Story Point | 2 |
| Deliver Time | Part 4 |

## US04.04.01
| UseCaseName |ViewReceivedRequestsForBook   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Owner of book sees all requests for a selected book |
| Trigger | Owner selects option to view pending requests for book |
| Precondition | Owner is authenticated<br>Owner has selected one of their books from their list of books |
| Postcondition | System displays a list of requests for the selected book |
| Basic flow | 1. System displays list of requests for the selected book |
| Exceptions |  |
| Rationale | Owner wants to see all the requests for a selected book so he can pick one to accept. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US05.01.01
| UseCaseName |AcceptBookRequest   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Accept a book request |
| Trigger | Owner selects a request from the list and chooses to accept it |
| Precondition | Owner Authenticated<br>Owner has opened the list of requests for a book |
| Postcondition | Status of book is changed to borrowed<br>All other requests for the book are declined |
| Basic flow | 1. Owner selects a request from the list and chooses to accept it<br>2.  The status of book is changed to borrowed<br>3. All other requests for the book are declined |
| Exceptions | |
| Rationale | Owner want to accept a request. |
| Story Point | 1 |
| Deliver Time | Part 4 |



## US05.02.01
| UseCaseName |DeclineBookRequest   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Decline a book request|
| Trigger | Owner selects a request from the list and chooses to decline it |
| Precondition | Owner Authenticated<br> Owner has opened the list of requests for a book |
| Postcondition | Request is removed from the list of requests |
| Basic flow | 1. Owner selects a request from the list and chooses to decline it<br>2. The request is removed from the list of requests |
| Exceptions |  |
| Rationale | Owner wants to decline a book request. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US05.03.01
| UseCaseName |AcceptNotification   |
| ------: | :------ | 
| Participating Actors | Borrower, Owner |
| Goal | Borrower is notified that one of their requests has been accepted |
| Trigger | An Owner accepts a book request from a Borrower |
| Precondition | Borrower Authenticated |
| Postcondition | Borrower is notified that one of their requests has been accepted |
| Basic flow | 1. Owner accepts a book request from a borrower<br>2. Borrower is notified that one of their requests has been accepted |
| Exceptions |  |
| Rationale | Borrower wants to be notified once one of his book request is accepted. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US05.04.01
| UseCaseName |ViewAcceptedBooks   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | Borrower is shown a list of their book requests that have been accepted |
| Trigger | Borrower opens their list of book requests |
| Precondition | Borrower Authenticated<br>Borrower has opened up their list of requests |
| Postcondition | System displays list of accepted requests |
| Basic flow | 1. Borrower opens list of book requests<br> 2. System displays list of book requests<br>3. Borrower filters list by accepted<br>4. System displays list of accepted requests  |
| Exceptions |  |
| Rationale | Borrower wants to see all the accepted requests. |
| Story Point | 2 |
| Deliver Time | Part 4 |
