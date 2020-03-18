# HtmlObjectModel\Container  





## Extend:

HtmlObjectModel\EntityAbstract

## Methods

| Name | Description |
|------|-------------|
|[addNode](#containeraddnode)|Adds a new node to the container.|
|[getNodes](#containergetnodes)|Get all the nodes.|

## Inherited methods

| Name | Description |
|------|-------------|
|__construct|Each html tag represents an entity.|
|__toString|See the magic __toString method in the  PHP documentation.|
|build|Builds the html code of the entity.|
|getAttributes|Returns a list of all attributes.|
|getTag|Getter for the entity tag.|
|setAttribute|Sets an HTML attribute for the entity.|



### Container::addNode  

**Description**

```php
public addNode (mixed $node, \number|string|null $nodeId)
```

Adds a new node to the container. 

 

**Parameters**

* `(mixed) $node`
: The new node.  
* `(\number|string|null) $nodeId`
: An optional id to node.  

**Return Values**

`\Container`




<hr />


### Container::getNodes  

**Description**

```php
public getNodes (void)
```

Get all the nodes. 

 

**Parameters**

`This function has no parameters.`

**Return Values**

`array`




<hr />

