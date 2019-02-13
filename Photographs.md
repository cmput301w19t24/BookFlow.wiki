## US08.01.01
| UseCaseName |AddPhotograph   |
| ------: | :------ | 
| Participating Actors | Owner |
| Goal | Add a photograph for a book.|
| Trigger | User click on the book photograph |
| Precondition | All old (or none) photographs has been attached to be book |
| Postcondition | The book photograh is changed to the one chosen by the user |
| Basic flow | 1. Click on add photograph button<br>2. Show phone directories and let the user to choose photographs<br>3. some image files are selected by the user<br>4. User click add button<br>t.the new photographs are added to the photograph list |
| Exceptions | 3.1 selected files are not all image files |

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