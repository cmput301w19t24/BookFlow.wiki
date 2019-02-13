# Table of Contents
0. [Format](#format)  
1. [US06.01.01](#US060101)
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

## US06.01.01
| UseCaseName |HandOvermyBook   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Hand over a book by scanning the book ISBN code and denoting the book as borrowed. |
| Trigger | Owner presses "Hand Over my Book" button|
| Precondition | User is at the page to press "Hand Over my Book" button |
| Postcondition | Owner successfully hands over the book. |
| Basic flow | 1. Owner presses "Hand Over my Book" button <br>2. Owner scans by book ISBN code<br>3. Book is denoted to be borrowed |
| Exceptions | 2.1 Owner did not successfully scanned the ISBN code.<br>2.2 System displays an error and prompts user to re-scan.<br> 2.3 System displays an error saying that the book cannot be borrowed. |

## US06.02.01
| UseCaseName |BorrowBook   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | Receive an accepted book by scanning the book ISBN code to confirm the borrower have borrowed it |
| Trigger | Borrower presses the button "Confirm Borrow" |
| Precondition | Borrower is at the page to confirm borrow |
| Postcondition | Borrower receives an accepted book |
| Basic flow | 1.Borrower presses the button "Confirm Borrow"2. Borrower scans by book ISBN code<br>3. The book is confirmed to be borrowed by the borrower|
| Exceptions | 2.1 System displays an error and prompts user to re-scan.<br>2.2 System displays an error saying that the book cannot be borrowed.|

## US06.03.01
| UseCaseName |ViewListBorrowed   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | View a list of books the borrower is borrowing, each book with its description and owner username. |
| Trigger | Borrower presses the button of "View my Borrow List" |
| Precondition | Borrower is at the page of pressing the button |
| Postcondition | List of book borrowed from the borrow is displayed |
| Basic flow | 1. Borrower presses the button of "View my Borrow List"<br>2. The borrow see a list of books the borrower is borrowing, each book with its description and owner username. |
| Exceptions | |

## US07.01.01
| UseCaseName |ReturnBook   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | Hand over a book I borrowed by scanning the book ISBN code to denote the book as available. |
| Trigger | Borrower press the button "Return Book" |
| Precondition | Borrower has the book to be returned at hand. |
| Postcondition | The book is denoted as available. |
| Basic flow | 1. Borrower press the button "Return Book"<br>2. Borrower scans by book ISBN code<br>3. The book is denoted as available |
| Exceptions | 2.1 System displays an error and prompts user to re-scan.|