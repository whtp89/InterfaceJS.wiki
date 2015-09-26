# Welcome to the InterfaceJS wiki!

## What is InterfaceJs?

Interface.js is a JavaScript library that implements interface functionality into the JavaScript language.

## How to use?

The following code is used to create a new interface.

`
var IPerson = interface({          
    name: String,         
    age: Number             
});
`

The above snippet creates an interface called **IPerson** with two members (name, age). Each interface member represents a property that will be extended into any other object using the **IPerson** interface.

Please note that the value of interface members are the constructors of the intended type. Example, since we want the **name** member to be of type **string** we pass in the **String** constructor as its value.

Interface members may **not** be initialized. Any attempt to initialize interface members will cause the program to throw an error. Interface members will be initialized to **null** by default.

### How to implement interface?

The following code snippet contains a simple object. The object may or may not contain properties.

`var someObject = {};`

The following code will extend the **someObject** object with the **IPerson** interface members. The members are initialized to **null** once in the new object.

`IPerson.extend(someObject);`

**someObject** now contains 2 extra properties it didn't have before (name, age). This is how **someObject** looks like at this point.

`someObject = { name: null, age: null }`

## To be continued...