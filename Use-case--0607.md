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
| UseCaseName |HandOverBook   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Hand over a book by scanning the book ISBN code and denoting the book as borrowed. |
| Trigger | Owner scans by book ISBN code |
| Precondition | User have the book to handover at hand |
| Postcondition | Owner successfully hands over the book. |
| Basic flow | 1. Owner scans by book ISBN code<br>2. Book is denoted to be borrowed<br>3. Owner successfully hands over the book. |
| Exceptions | 2.1 Owner did not successfully scanned the ISBN code.<br>2.2 System displays an error and prompts user to re-scan.<br> 2.3 System displays an error saying that the book cannot be borrowed. |

## US06.02.01
| UseCaseName |BorrowBook   |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | Receive an accepted book by scanning the book ISBN code to confirm the borrower have borrowed it |
| Trigger | Borrower scans by book ISBN code |
| Precondition | The book that the borrower wants to borrow is an accepted book |
| Postcondition | Borrower receives an accepted book |
| Basic flow | 1. Borrower scans by book ISBN code<br>2. The book is confirmed to be borrowed by the borrower<br>3. Borrower receives the book. |
| Exceptions | 2.1 System displays an error and prompts user to re-scan.<br>2.2 System displays an error saying that the book cannot be borrowed.|

## US06.03.01
| UseCaseName |HandOverBook   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Hand over a book by scanning the book ISBN code and denoting the book as borrowed. |
| Trigger | Owner scan by book ISBN code |
| Precondition | Owner have the book to hand over at hand |
| Postcondition | Book is denoted to be borrowed |
| Basic flow | 1. Owner scan by book ISBN code<br>2. Book is denoted to be borrowed<br>3. Owner successfully borrowed the book. |
| Exceptions | 2.1 Owner did not successfully scanned the ISBN code.<br>2.2 System displays an error and prompts user to re-scan.<br> 2.3 System displays an error saying that the book cannot be borrowed. |