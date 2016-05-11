Suppose we have a class representing a user with some basic properties:

    package it.inspired.exporter.test;

    import it.inspired.exporter.annotation.ExpoElement;
    import it.inspired.exporter.annotation.Unexportable;

    @ExpoElement
    public class User {

        private String name;
        private String surname;
        private String login;
        private String password;

        public User(String name, String surname, String login, String password) {
            super();
            this.name = name;
            this.surname = surname;
            this.login = login;
            this.password = password;
        }
	
        public String getName() {
            return name;
        }
        public void setName(String name) {
            this.name = name;
        }
	
        public String getSurname() {
            return surname;
        }
        public void setSurname(String surname) {
            this.surname = surname;
        }
	
        public String getLogin() {
            return login;
        }
        public void setLogin(String login) {
            this.login = login;
        }
	
        @Unexportable
        public String getPassword() {
            return password;
        }
        public void setPassword(String password) {
            this.password = password;
        }	
    }

As you can se the User class is annotated with @ExpoElement that tells the framework that the data contained can be exported accessing all the properties via reflection. The only property to exclude is the password that is marked @Unexportable.