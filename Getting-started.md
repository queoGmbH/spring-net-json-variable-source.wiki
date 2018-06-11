# Simple configuration without validation of the json-File
## Creating the json-file
Add a new json-File to your project using spring.net. The json must at least contain an empty object.
![the json-file](https://raw.githubusercontent.com/queoGmbH/spring-net-json-variable-source/master/readme/json.png)

## Adding the (new) variable source
Just go to your Spring-Configuration-File and add the object, where the value of location should reference the json-File:
![Add variable source](https://raw.githubusercontent.com/queoGmbH/spring-net-json-variable-source/master/readme/springconfig.png)

That's it! Now the variables declared in the json-File will be resolved.

# Extended configuration with validation of the json-File
## Creating the schema-file
