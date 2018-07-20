**Input Form Validator **

The method we will use makes it easier to manage forms with many fields, and it also allows us to more easily validate data that is entered, this includes:

* Basic validation using the built-in Angular 2 Validators
* Custom validation using our own custom validators
* Multiple validations for a single input field
* Asynchronous validation (e.g. checking if a username is already taken)


Angular 2 forms work with two main components: Controls and Control Groups

Controls
“ Controls have values and validation state, which is determined by an optional validation function.”
A Control can be bound to an input element, and takes 3 arguments (all optional); a default value, a validator and a asynchronous validator.

For example

this.username = new Control('Default value', Validators.required, UsernameValidator.checkIfAvailable);

