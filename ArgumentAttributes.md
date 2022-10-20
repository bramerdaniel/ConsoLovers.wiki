# Attributes for the argument classes

There are four attributes that derive from 'CommandLineAttribute' at the moment. 
All of them can be used to decorate a property (normal fields are not supported) of your 'argument' class in order to give it a special meaning.
- [[Argument|ArgumentAttribute]]
- [[Option|OptionAttribute]]
- [[IndexedArgument|IndexedArgumentAttribute]]
- [[Command|CommandAttribute]]

Additionally there are some attributes that can be used to modify the behavior of the toolkit when is processes one of the defined arguments. The listed attributes are used for an automatic help genetation and validation.
- [[HelpTextAttribute|HelpTextAttribute]]
- [[DetailedHelpTextAttribute|DetailedHelpTextAttribute]]
- [[ArgumentValidatorAttribute|ArgumentValidatorAttribute]]