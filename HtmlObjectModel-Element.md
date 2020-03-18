HtmlObjectModel\Element
===============

An entity of type Element represents an HTML element that does not support children,
such as HR or INPUT, for example.

This abstract class is necessary so that there is a way for the user of the Html Object Model
to be able to identify if it is an element, container or any of the two.


* Class name: Element
* Namespace: HtmlObjectModel
* Parent class: [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)





Properties
----------


### $attributes

    protected string[] $attributes = []

List with the attribute = value pairs of the HTML entity.



* Visibility: **protected**


### $tag

    protected mixed $tag





* Visibility: **protected**


Methods
-------


### __construct

    mixed HtmlObjectModel\EntityAbstract::__construct(string tag)

Each html tag represents an entity.



* Visibility: **public**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)


#### Arguments
* tag **string** - &lt;p&gt;Tag of the HTML entity.&lt;/p&gt;



### build

    string HtmlObjectModel\EntityAbstract::build()

Builds the html code of the entity.



* Visibility: **public**
* This method is **abstract**.
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)




### getTag

    string HtmlObjectModel\EntityAbstract::getTag()

Getter for the entity tag.



* Visibility: **public**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)




### setAttribute

    \HtmlObjectModel\EntityAbstract HtmlObjectModel\EntityAbstract::setAttribute(string name, string|\HtmlObjectModel\number value)

Sets an HTML attribute for the entity.

If the attribute is already configured, it updates the value.

* Visibility: **public**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)


#### Arguments
* name **string** - &lt;p&gt;Attribute name.&lt;/p&gt;
* value **string|HtmlObjectModel\number** - &lt;p&gt;Attribute value.&lt;/p&gt;



### getAttributes

    string[] HtmlObjectModel\EntityAbstract::getAttributes()

Returns a list of all attributes.



* Visibility: **public**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)




### buildAttributes

    string HtmlObjectModel\EntityAbstract::buildAttributes()

Builds the html code of the attributes.



* Visibility: **protected**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)




### __toString

    string HtmlObjectModel\EntityAbstract::__toString()

See the magic __toString method in the  PHP documentation.



* Visibility: **public**
* This method is defined by [HtmlObjectModel\EntityAbstract](HtmlObjectModel-EntityAbstract)



