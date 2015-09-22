## General

Minventar makes use of the MongoDB for data persistence. This pages covers the details for the database schema.

## Schema
![](https://github.com/fashionforhome/minventar/blob/master/wiki/MinventarWikiUML.png)

### Explanation: 

There are two collections 'resource_type' and 'resource'. The type of a recource is defined by a reference to the 'resource_type' collection. 'attribute_definition' and 'attribute' are only embedded documents.

## Example documents

 
### resource_type
{
    "_id" : ObjectId("55debea1a6bb332c08000034"),
    "name" : "Employee",
    "is_bundle" : false,
    "attributes" : [
        {
            "name" : "Name",
            "type" : "String"
        },
        {
            "name" : "Job title",
            "type" : "String"
        }
    ]
}

### resource
{
    "_id" : ObjectId("55debee1a6bb332c08000036"),
    "name" : "Employee_1",
    "type" : ObjectId("55debea1a6bb332c08000034"),
    "attributes" : [
        {
            "name" : "Name",
            "value" : "Max"
        },
        {
            "name" : "Job title",
            "value" : "Developer"
        }
    ]
}