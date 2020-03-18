# HtmlObjectModel\EntityAbstract  

Abstraction for html entities.

This abstract class is necessary so that there is a way for the user of the Html Object Model
to be able to identify if it is an element, container or any of the two.  





## Methods

| Name | Description |
|------|-------------|
|[__construct](#entityabstract__construct)|Each html tag represents an entity.|
|[__toString](#entityabstract__tostring)|See the magic __toString method in the  PHP documentation.|
|[build](#entityabstractbuild)|Builds the html code of the entity.|
|[getAttributes](#entityabstractgetattributes)|Returns a list of all attributes.|
|[getTag](#entityabstractgettag)|Getter for the entity tag.|
|[setAttribute](#entityabstractsetattribute)|Sets an HTML attribute for the entity.|




### EntityAbstract::__construct  

**Description**

```php
public __construct (string $tag)
```

Each html tag represents an entity. 

 

**Parameters**

* `(string) $tag`
: Tag of the HTML entity.  

**Return Values**

`void`


**Throws Exceptions**


`\UnexpectedValueException`
> Throws an UnexpectedValueException exception if the $tag value is zero lenght.

<hr />


### EntityAbstract::__toString  

**Description**

```php
public __toString (void)
```

See the magic __toString method in the  PHP documentation. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### EntityAbstract::build  

**Description**

```php
public build (void)
```

Builds the html code of the entity. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### EntityAbstract::getAttributes  

**Description**

```php
public getAttributes (void)
```

Returns a list of all attributes. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string[]`




<hr />


### EntityAbstract::getTag  

**Description**

```php
public getTag (void)
```

Getter for the entity tag. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`string`




<hr />


### EntityAbstract::setAttribute  

**Description**

```php
public setAttribute (string $name, string|\number $value)
```

Sets an HTML attribute for the entity. 

If the attribute is already configured, it updates the value. 

**Parameters**

* `(string) $name`
: Attribute name.  
* `(string|\number) $value`
: Attribute value.  

**Return Values**

`\EntityAbstract`




<hr />

