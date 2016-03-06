AbstractForm tries to make editing simple Java beans as easy as possible. It also tries to guide you towards good UX for the forms you build to edit your beans. It for example by default uses [eager validation](Eager-Validation), so that users cannot click save until they have filled in a proper input. This also makes your job a bit easier.

Like the core Vaadin, AbstractForm supports JSR-303 style validation (as well as other programmatic validation). In the example in this page, we use a following bean:

    public class Person {
        private int id;
    
        @NotNull
        @Size(min = 3, max = 15)
        private String firstName;
        private String lastName;
        
        @NotNull
        private Integer age;
    
        private List<Address> addresses = new ArrayList<Address>();
    
        private List<Group> groups = new ArrayList<Group>();
    
        // getters/setters omitted
    }

To create a re-usable form for that bean you could use following class:

    public static class PersonForm extends AbstractForm<Person> {

        private MTextField firstName = new MTextField("Name");
        private IntegerField age = new IntegerField("Age");

        @Override
        protected Component createContent() {
            return new MVerticalLayout(firstName, age
                    getToolbar());
        }

    }

The above class only allows user to edit firstName and age properties. The getToolbar() method, which you can override (see implementation), contains basic Save, Cancel and Delete buttons, which appear if related handlers have been set.

## Handlers

You can define handlers inside your form class or separately, which ever suits better for your architecture. If you are using the default *getToolbar()*, setting handlers also make a related button appear in the UI. Save button is only active (by default, see *protected void adjustSaveButtonState()* method), if the form has unsaved changes and, if the form uses eager validation, the changes pass all validation.

All handlers are functional interfaces with only one parameter, the currently edited bean.

NOTE: You are by no means tied to using these handlers, you can also just add your own save/cancel features or tie it to automatic saving.

TIP: If you want to use the built in handlers and buttons, but don't like how buttons are enabled/disabled by default, override methods *adjustSave(Reset/Deleted)ButtonState*.

### SaveHandler

An example usage for SaveHandler (as lambda expression):

    form.setSavedHandler(entity -> service.save(entity));

### ResetHandler

An example usage for ResetHandler (as method reference):

    form.setResetHandler(this::closeEditor);

### DeleteHandler

An example usage for DeleteHandler (as lambda expression):

    form.setDeleteHandler(entity -> service.remove(entity));

## Assigning bean for editing

Assigning bean for editing is done with *setEntity(T entity)* method, for example: 

   form.setEntity(person);

For good UX, it is suggested that you also focus a field from your form. You can use e.g. the helper method *focusFirst()*.

## Helper for "popup" usage

In apps that target desktop users, it is often handy to show the form in a (modal) popup. The form has a built in helper method *openInModalPopup()* for this use case. It also automatically focuses the first field inside the popup for better default UX.

Opening with the helper method:

    form.openInModalPopup();

There is also helper to return the popup (if currenly open) and to close it:

    Window popup = form.getPopup();
    // or you can use shorthand to close it, e.g. in reset handler
    form.closePopup();

## Editing "nested properties"

AbstractForm supports nested properties. Fields that edit nested properties must be annotated with @PropertyId annotation and nested properties must be explicitly defined. An example of such form below:

    public static class PersonForm extends AbstractForm<Person>
        @PropertyId("address.type")
        EnumSelect<Address.AddressType> type = new EnumSelect<>();
        @PropertyId("address.street")
        MTextField street = new MTextField().withInputPrompt("street");
        @PropertyId("address.city")
        MTextField city = new MTextField().withInputPrompt("city");
        @PropertyId("address.zipCode")
        MTextField zipCode = new MTextField().withInputPrompt("zip");
        
        public PersonForm() {
            setNestedProperties("address.street","address.city", "address.zipCode", "address.type");
        }
        
        // ....
        
    }

## Cross-field validation

AbstractForm (or technically speaking MBeanFieldGroup which it uses behind the scenes) supports cross-field validation. Both JSR 303 style bean level validators and a programmatic validators are supported.




