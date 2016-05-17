The most important feature of the framework is the way nested objects are managed. Suppose we have another java class referencing the _User_ class defined in the [[Basic Example]].

    @ExpoElement
    public class Book {
        private User author;
        private String title;
        private String iban;

        public Book(User author, String title, String iban) {
            super();
            this.author = author;
            this.title = title;
            this.iban = iban;
        }

        /* getter and setter */
    }

Trying to export the following list with a _TextEporter_:

    List<Book> list = new ArrayList<Book>();
    list.add( new Book( new User( "John", "Doe", "jodoe", "john.doe.1" ), "Title One", "12345" ) );
    list.add( new Book( new User( "Jane", "Doe", "jadoe", "jane.doe.2" ), "Title Two", "54321" ) );

The result is:

    "12345";"Title One";"jodoe";"John";"Doe"
    "54321";"Title Two";"jadoe";"Jane";"Doe"

Where the first column is the iban, then the book title and finally the complete user properties.
If we are not interested in exporting the entire set of properties for the User class we can annotate the getter of the author property in that way:

    @ExpoProperty(value="name")
    public User getAuthor() {...}

to have just the name or:

    @ExpoProperties( property = {@ExpoProperty(value="name"), @ExpoProperty(value="surname")} )
    public User getAuthor() {...}

to have name and surname only. 

**Note that the annotation in the getter method overwrite what defined in the User class. Therefore if, for example, the User class is marked as @Unexportable, when nested in another object the annotation is ignored, and the user data is exported as part of the including object.**

#Inheritance
To explain how to manage inheritance suppose we have a class _Person_:

    public class Person {
        private String name;
        private String surname;
        /* getter and setter */
    }

and the class User that extends the class Person adding the properties _login_ and _password_:

    public class User extends Person {
        private String login;
        private String password;
        /* getter and setter */
    }

Annotating the class _User_ with _@ExpoElement_ we have three options for the property _value_:

1. _@ExpoElement( value = ExportType.CLASS )_ which is the default value and telling the framework that all the properties from class and superclass can be exported. The output is exactly the same shown in the [[Basic Example]];

2. _@ExpoElement( value = ExportType.SUPERCLASS )_ where only the properties defined in the superclass _Person_ are taken into account for the export process. The output in that way is:

    "John";"Doe"

    "Jane";"Doe"

3. _@ExpoElement( value = ExportType.IGNORE )_ where the entire set of properties from class and superclass are completely ignored. The output is empty.