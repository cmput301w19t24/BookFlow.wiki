# Table of Contents
0. [Format](#format)  
1. [US04.01.01](#US040101)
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

## US04.01.01
| UseCaseName |RequestBook  |
| ------: | :------ | 
| Participating Actors | Borrower, Owner |
| Goal | Borrower sends a request to an Owner for a book that is not currently accepted or borrowed. |
| Trigger | Borrower selects option to request a book |
| Precondition | Borrower is authenticated<br>System prompts for type of action |
| Postcondition | Owner receives book request<br>Pending book request is noted in Borrower's account |
| Basic flow | 1. System prompts for book name<br>2. Borrower enters name of book<br>3. System shows list of book that matches the name entered<br>4. Borrower selects the desired book<br>5. System displays description of selected book<br>6. Borrower confirms that they want to request the selected book<br>7. System sends a request to the owner for the selected book<br>8. Pending request is noted in Borrowers account |
| Exceptions | 3. No matching books found<br>3.1 indicate that no books found<br>3.2 reprompt user for a different book name<br>6. Borrower does not want the selected book<br>6.1 System returns to the page displaying the list of matching books |