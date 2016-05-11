#Excluded Properties

In the section [[Basic Example]] we saw how to exclude a property in a model using the annotation @Unexportable. If there is a recurrent property in every exported model it is possible to redefine the method getExcludedProperties in that way:

    private TextExporter txtexporter = new TextExporter(){
        protected List<String> getExcludedProperties() {
            return Arrays.asList( new String[]{"password", ...} );
        };
    };