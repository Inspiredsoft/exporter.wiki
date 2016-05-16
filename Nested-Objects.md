The most important feature of the framework is the way nested objects are managed. Suppose we have another java class referencing the User class defined in the [[Basic Example]].

    @ExpoElement
    public class Book {
        private User author;
        private String title;
        private String iban;

        /*
             getter and setter omissis
        */
    }