Download Link: https://assignmentchef.com/product/SOLVED-Csci-2540-assignment-4

<p>In this assignment, you will write a program to simulate an inquiry system of a small library.<br/>
You will need to write four classes: Book, BookSearch, BookIdAlreadyExistException, and<br/>
BookNotFoundException.<br/>
The program should operate as follows:<br/>
First, read the library catalog from an input data file and store them into an array of Book type.<br/>
The data file should be named assg4_catalog.txt.<br/>
In the input file, there is one line per book, and these lines have the following format:<br/>
bookId title isbn author category<br/>
The bookId, title, isbn and author are strings while category is a character (‘F’ if the book is<br/>
fiction; ‘N’ if it is a non-fiction book). Each column is separate by a TAB key. For simplicity,<br/>
assume each column is only one word. If the book title includes multiple words, use “_” to<br/>
connect them. A sample file is posted on Canvas.<br/>
You need to create an array of Book type to store all the books. While reading each book, if a<br/>
bookId already exists, the program should throw an BookIdAlreadyExistException. Your<br/>
program should handle this exception by printing a message and then skipping the rest of the line<br/>
and continue reading from the file.<br/>
Once the program finishes reading, it should display all the books (except the ones with book id<br/>
already existing) and print the total number of books in the catalog.<br/>
Next, read from standard input a customer’s inquiry with a given bookId. If the book is found, it<br/>
prints the information of the book. The output should include the bookId, title, isbn, author, and<br/>
category (“Fiction” or “Non-Fiction”), printed on a single line. If the book is not found, it will<br/>
print an error message. In either case, your program should allow the customer to continue to<br/>
inquiry about other books. When the user enters “STOP” for bookId, it means the end of the<br/>
customer’s inquiry.<br/>
You need to write two exception classes: BookIdAlreadyExistException and<br/>
BookNotFoundException. Both should be defined as checked exceptions. Each class should<br/>
include two constructors. One is the default constructor, and the other is a one-parameter<br/>
constructor and the parameter type is String.<br/>
Program Structure:<br/>
2<br/>
Your source code should be developed in four files: Book.java, BookSearch.java,<br/>
BookIdAlreadyExistException.java, and BookNotFoundException.java.<br/>
Book.java will contain the class definition for a book according to the requirements specified<br/>
below. BookSearch.java will be the application program with main method that reads from input<br/>
file, stores the data into an array, and runs the simulation of the inquiry. It should also include<br/>
exception handling code. BookIdAlreadyExistException.java and<br/>
BookNotFoundException.java will define the two types of exceptions.<br/>
Each catalog item should be an object of the Book class. Define a separate instance variable of<br/>
the appropriate type for the five pieces of information about each book. Instance variables should<br/>
be maintained as private data. Only one constructor with five parameter is needed. Besides<br/>
the constructor, the following methods are required for the Book class.<br/>
• The get method for each instance variable.<br/>
• The toString method that takes no parameter and returns all the information of the book<br/>
as a combined string, including bookId, title, isbn, author, and “Fiction” or “Non-Fiction”<br/>
for category.<br/>
• A static method bookSearch that takes three input parameters: (1) an array of Book<br/>
objects that represent the entire catalog; (2) an integer specifying how many books are<br/>
actually in the array; and (3) a string representing a bookId. The method should search<br/>
the array of books looking for the book with the given bookId as specified by the third<br/>
parameter. The method should return the index within the array. If it cannot find the item,<br/>
the method should throw a BookNotFoundException but it is not handled in this method.<br/>
Instead it will be handled in the main method where it is called.<br/>
Sample Catalog file:<br/>
A10001 Emma 0486406482 Austen F<br/>
L12345 My_Life 0451526554 Johnson N<br/>
D21444 Life_Is_Beautiful 1234567890 Marin F<br/>
A10001 West_Story 0486406483 Baker F<br/>
C11111 Horse_Whisperer 1111111111 Evans F<br/>
R25346 Japanese_Dictory 1234123488 Moon N<br/>
Note: if you use Eclipse, the input file should be placed in your Java project folder (i.e., outside<br/>
of src folder).<br/>
Technical Notes<br/>
• At the top of EVERY Java file you create, you must include a comment which states your<br/>
name and what the program does. Follow the standard “Javadoc” commenting style<br/>
(/** ……. */) for formatting your comments.<br/>
• YOU MUST PROVIDE COMMENTS for EVERY method that is included in your<br/>
class. Follow the standard “Javadoc” commenting style (/** ……. */) for formatting<br/>
3<br/>
your comments and include @param for each parameter and @return if there is a return<br/>
type that is not void. You should also include Javadoc comments before each constructor.<br/>
• You do not need to finish writing the entire class before you can start testing it.<br/>
• Programs that do not compile will receive an automatic grade of “F”.<br/>
Submission instructions:<br/>
You need to submit your programs electronically on Canvas.<br/>
Please use a named package for each of your assignment. For example, for assignment 4,<br/>
create a new package and name your package as assg4_yourPirateId (use lower case for<br/>
your pirate id), such as assg4_smithj21. You also need to include a statement such as<br/>
“package assg4_smithj21;” at the beginning of each of your .java file (it will be<br/>
automatically generated in Eclipse if you create the class inside the given package). Please<br/>
follow this naming convention exactly for all future assignments. You will be deducted<br/>
points for not doing so.<br/>
When you submit your files to Canvas, please submit a zip file with your package folder<br/>
inside the zip file. The package folder should include only .java files (make sure you<br/>
include .java files, not .class files). The name of the folder should match with your<br/>
package name. (You can use 7-zip software to zip files/folder). Once your zip file is<br/>
unzipped, it will generate a folder that matches your package name.</p>

Contact Email: Contact@assignmentchef.com