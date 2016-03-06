AbstractForm and the low level MBeanFieldGroup support cross-field validation. Both JSR 303 style bean level validators and a programmatic validators are supported. See more details from [Cross Field Validation](Cross-Field-Validation).

NOTE: Bean level validators are only executed if all property level validators pass. If they do, then all bean level validators are executed. So, unlike with property level validations with Vaadin, the validation doesn't stop for the first invalid validator.

If you use bean level validators, you should also decide how to show possible validation errors for them. Abstract field contains a method called *Component getConstraintViolationsDisplay()* that returns a built in display for bean level validation errors. Easiest way is to use that and show that somewhere in your UI. If you want to handle them manually, MBeanFieldGroup contains a method *public Collection<String> getBeanLevelValidationErrors()* that you can use to retrieve current bean level validation constraint messages.

Alternatively you can target bean level validation errors to be displayed on certain fields. See sub topics for more details.

## MValidator interface

MValidator is a well typed sister for the Validator in the Vaadin core. The parameter the *validate* method gets is of the type of bean that is edited, so it can be used for bean level (or "cross-field") validation as well. Those can be added to AbstractForm or MBeanFieldGroup using *addValidator* method.

An example usage for form editing Reservation beans:

    addValidator(reservation -> {
        if (reservation.getStart().getTime() > reservation.getEnd().
                getTime()) {
            throw new Validator.InvalidValueException(
                    "End time cannot be before start time!");
        }
    });

Optionally you can specify which Fields are related to this validator. If you specify the fields, the error message is shown on those fields.

## JSR 303 style validators

With JSR 303 style bean level validators, it is enough to just present the validator in the edited class.

You can use *public void setValidationGroups(Class<?>... validationGroups)* to specify which validators should be taken into account, but note, that groups are not taken into account for property level validators.

If you want to direct error messages of bean level validation to certain field(s), use     *setValidationErrorTarget* method, e.g. :

    setValidationErrorTarget(FieldMatch.class, verifyEmail);

## Full usage example

Refer to [CrossFieldValidation](https://github.com/viritin/viritin/blob/master/src/test/java/org/vaadin/viritin/it/CrossFieldValidation.java) in the add-ons integration tests for full usage examples.
