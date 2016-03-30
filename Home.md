#Velocity Template Mediator 

This is a synapse mediator that uses to create xml/json segments out of templates. You can alter the message body or create properties out of templates and do many many stuff with this.
This mediator uses Apache Velocity behind the scene as the template engine.So basically any thing you can do with template enging is possible with this Velocity Template mediator.

Features:
* Suport transforming arrays
* Conditional transformations
* Improved readability

##Syntax:

Let's go through a simple one to one mapping use case to identify the basic elements and syntax of Velocity Template mediator.
```xml
	<velocityTemplate media-type="xml" xmlns="http://ws.apache.org/ns/synapse">
	   <format>
	      <person xmlns="">
	         <name>$name</name>
	         <age>$age</age>
	      </person>
	   </format>
	   <args>
	      <arg name="name" expression="//name" type="string"/>
	      <arg name="age" expression="//age" type="string" />
	   </args>
	   <target target-type="body"/>
	</velocityTemplate>
```

Let's go through each element .. 

```xml
<velocityTemplate/>
```
This is the root element for the mediator. Between these tags , all the configurations are contained.
```xml
<format/>
```
This provides the format of the template. As you can see the value of the format is 
```xml
      <person xmlns="">
         <name>$name</name>
         <age>$age</age>
      </person>
```
So the output from the mediator will be this format. xmlns="" is there to suppress the default synapse namespace.
  $name and $age are the place holders for values.
```xml
   <args>
      <arg name="name" expression="//name" type="string"/>
      <arg name="age" expression="//age" type="string" />
   </args>
```
 This is the list of arguments. As you can see there are <arg/> elements inside <args>
 
```xml
<arg/>
```
 This is the single argument element. There are 3 attributes for an argument.
 name - name of the argument , you place this value fronted by $ mark in the template , Eg :- $name
expression- this is the expression that give the output. It is a Synapse Xpath so it support $ctx, get-property() like synapse variables and functions.
type- This represents the type of the resultant. There are following possible values.

*string- output is a string 
*om- output is a om element

if type is kept empty , mediator will treat it as an Object.It's type may be whatever inherited. 


```xml
<target target-type="body"/>
```
The last element of the mediator. This represent the target; The entity that output should be set to.
There are several important attributes in this tag, some are conditional. That means only for certain type those attributes are supported.

target-type : This represent the target type , it can be any of following values


* envelope -replaces the envelop
* header- add output as a header block of the soap header
* body - replaces the body
* property- output is set to a property. if the output is set to property , then following attributes are applicable.
    * name- property name
    * scope- property scope
    * property-type- type of the property 
        * string
        * om


			






