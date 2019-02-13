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
| Trigger | Owner scan by book ISBN code |
| Precondition | User have the book to handover at hand |
| Postcondition | Book is denoted to be borrowed |
| Basic flow | 1. Owner scan by book ISBN code<br>2. Book is denoted to be borrowed<br>3. Owner successfully borrowed the book. |
| Exceptions | 2.1 Owner did not successfully scanned the ISBN code.<br>2.2 System displays an error and prompts user to re-scan.<br> 2.3 System displays an error saying that the book cannot be borrowed. |