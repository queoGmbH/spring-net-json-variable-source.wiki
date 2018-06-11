# Simple configuration without validation of the json-File
For using the spring.net-json-variable-source you just need a json-file and add the variable source to the spring-config.
## Creating the json-file
Add a new json-File to your project using spring.net. The json must at least contain an empty object.

## Adding the (new) variable source
Just go to your Spring-Configuration-File and add the object, where the value of location should reference the json-File:
![Add variable source](https://raw.githubusercontent.com/queoGmbH/spring-net-json-variable-source/master/readme/springconfig.png)

That's it! Now the variables declared in the json-File will be resolved.

# Extended configuration with validation of the json-File
By adding a schema for your json, you can enable validation and intellisense for the config-File.

## Creating the schema-file
Create a json-schema-File as you created the config-File so it is added to the project. For some inspiration on how to write a schema for a json-file have a look at [http://json-schema.org/](http://json-schema.org/).
![A sample schema](https://raw.githubusercontent.com/queoGmbH/spring-net-json-variable-source/master/readme/schema.png)

## Reference the schema in the json-file
Add a "$schema" entry with a reference to the schema in the json-file.
![the json-file](https://raw.githubusercontent.com/queoGmbH/spring-net-json-variable-source/master/readme/json.png)

Hint: Sometimes the $schema entry is not enough for Visual Studio to enable intellisense. Open the json-file and drag-and-drop the schema-file in the "Schema"-textbox above the json-content.