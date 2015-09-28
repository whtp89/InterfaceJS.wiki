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

`IPerson.extend( someObject );`

**someObject** now contains 2 extra properties it didn't have before (name, age). This is how **someObject** looks like at this point.

`someObject = { name: null, age: null }`

### How to check for implementation

Once an object is extended by an interface you can check if all interface members have been properly implemented. The following code returns **true** or **false** based on whether the properties have been implemented.

`IPerson.implemented( someObject )`

In the above case the code will return **false** since the name and age properties are still **null**.

### Proper implementation

A proper implementation can only be achieved when all extended interface properties are **not** null and they are of the expected type.

Since we declared "name" to be of type **string** and "age" as type **number**, we have to make sure the implemented properties are of these types (string, number).

`someObject.name = "John Doe";`
`someObject.age = 26;`

`IPerson.implemented( someObject ); // returns true.`

Any other value type other than the ones declared in the interface (i.e. String, Number, Function, etc) will cause **.implemented** to fail and return false.

### How can we make sure that an object extends an interface?

In some cases we want to make sure (or check) that an abject extends an interface. to do that we use the following method.

`IPerson.usedby( someObject ); // returns true.`