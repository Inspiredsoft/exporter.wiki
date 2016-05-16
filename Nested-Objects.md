The most important feature of the framework is the way nested objects are managed. Suppose we have another java class referencing the User class defined in the [[Basic Example]].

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

        /* getter and setter omissis */
    }