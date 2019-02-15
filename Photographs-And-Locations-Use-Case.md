## US08.01.01
| UseCaseName |AddPhotograph   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Add a photograph for a book.|
| Trigger | User click on the book photograph |
| Precondition | All old (or none) photographs has been attached to be book |
| Postcondition | The book photograph is changed to the one chosen by the user |
| Basic flow | 1. Click on add photograph button<br>2. Show phone directories and let the user to choose photographs<br>3. some image files are selected by the user<br>4. User click add button<br>t.the new photographs are added to the photograph list |
| Exceptions | 3.1 selected files are not all image files |
| Rationale | User wants to add a photograph to a book. |
| Story Point | 3 |
| Deliver Time | Part 4 |


## US08.02.01
| UseCaseName | DeletePhotograph |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Delete some photographs of a book.|
| Trigger | User click delete photographs button |
| Precondition | All photographs attached to the book |
| Postcondition | All selected photographs are removed from photograph list |
| Basic flow | 1. Click on delete photograph button<br>2. List all attached photographs and let the user choose photographs<br>3. Some photographs are selected by the user<br>4. User click delete button<br>5. All selected photographs are removed from photograph list |
| Exceptions | No exceptions |
| Rationale | User wants to delete an unwanted photograph of a book. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US08.03.01
| UseCaseName |AddPhotograph   |
| ------: | :------ | 
| Participating Actors | Owner or borrower |
| Goal | View photograph list of a book.|
| Trigger | User click on view photographs button |
| Precondition | User is in "book information" screen |
| Postcondition | User is in "photograph list" screen, all photographs shown |
| Basic flow | 1. Click View photographs button<br>2. Show the very first photograph attached<br>3. Left and right scroll buttons are provided for user to see next or previous photograph<br>4. Back button is provided to go back to book information screen |
| Exceptions | 1.1 If no photographs attached to the book, "No photographs" should be displayed |
| Rationale | User wants to view all the photographs of a book. |
| Story Point | 2 |
| Deliver Time | Part 4 |


## US09.01.01
| UseCaseName | SpecifyLocation |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Specify a book receiving location on the map |
| Trigger | When the user accept a book request |
| Precondition | The book request is accepted |
| Postcondition | The geo location is specifies and visible to both owner and borrower |
| Basic flow | 1. User click accept request button<br>2. Show a screen of a map and let the user to select a location<br>3. The user click a location and press done button<br>4. the geo location is uploaded |
| Exceptions | 3.1 If no location is specified, give a message force the user to select location, or no location uploaded, or acceptance denied |
| Rationale | User wants to denote the receiving location. |
| Story Point | 3 |
| Deliver Time | Part 4 |


## US09.02.01
| UseCaseName | ViewLocation |
| ------: | :------ | 
| Participating Actors | Borrower |
| Goal | View a book receiving location on the map |
| Trigger | When the user click view location button |
| Precondition | The book request screen |
| Postcondition | Show a screen with a map and with the reveiving location centered |
| Basic flow | 1. User click view location button<br>2. Show a screen of a map with the receiving location on the center of the map, highlighted or tagged<br>3. A back button is provided for the user to go back
| Exceptions | 3.1 If no location is specified, Show empty map, or diaplay "No location specified, please contact the book owner" |
| Rationale | Borrower wants to know where to get the book. |
| Story Point | 2 |
| Deliver Time | Part 4 |
