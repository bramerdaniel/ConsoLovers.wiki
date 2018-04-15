### InputBox

The InputBox class can be used to get user input from the console.   
The first constructor parameter is the 'label' that is displayed to the user, to indicate what kind of input is expected.

```C#
   var username = new InputBox<string>("Enter name : ").ReadLine();
```

This input is type save to make it easy to get e.g. an integer value form the user.
```C#
   var age = new InputBox<int>("Enter your age : ").ReadLine();
```
Password input is also supported out of the box (masked with a character like '*')

```C#
   var password = new InputBox<string>("Enter password : ") { IsPassword = true }.ReadLine();
```
Something that comes handy when you normally do not change a value and need a default value e.g. for a server adress.

```C#
   var address = new InputBox<string>("Enter server : ", "http://some/ugly/long/defaultaddress.com").ReadLine();
```

See the [InputBoxDemo](https://github.com/bramerdaniel/ConsoLovers/tree/master/src/DemoApplications/InputBoxDemo) for more information.