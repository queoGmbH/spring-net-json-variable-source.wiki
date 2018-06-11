# Frequently asked questions
## Where to configure the Variable source?
The variable source can be configured by adding the type in the spring config like this:
***
`<object name="appConfigPropertyHolder"
          type="Spring.Objects.Factory.Config.VariablePlaceholderConfigurer, Spring.Core">
    <property name="VariableSources">
      <list>
        <object type="Spring.Objects.Factory.Config.JsonVariableSource, Spring.JsonVariableSource">
          <constructor-arg name="location" value="~\bin\Config\Spring.Properties.json" />
        </object>
      </list>
    </property>
  </object>`
***
The value of the constructor-arg "location" must reference the json file.

## Where to locate the json-file?
There is no restriction on where to locate the json-file. It just should be available for the app.

## How does the variable-source know, that it should validate the json?
The validation against the schema is optional. If the json contains an entry "$shema" with a valid reference to a schema file, the json-variable-source will validate the json against the schema. Otherwise there will be no validation at all.

## How to write a json-schema
Have a look at http://json-schema.org/ 