A org.osiam.resources.scim **Group** Object holds all relevant data from a Group.

At this wiki we only document the getter and setter of the single attributes.
For a explanation about the "meaning" of the single fields please have a look at the [documentation](http://www.simplecloud.info/specs/draft-scim-core-schema-01.html#group-resource) of [System for Cross-domain Identity Management](http://www.simplecloud.info/)


Chapters:
- [Getting and Setting of Attributes](https://github.com/osiam/scim-schema/wiki/Group#getting-and-setting-of-attributes)

Attributes


### Getting and Setting of Attributes

A Group can be build by using his Builder

```
Group group = new Group.Builder()
                 //all need variables
                 .build();
```

To explain all getter and setter we use a 


```
Group group;
```

object to explain all getter and a 


```
Group.Builder builder;
```

object to explain all setter.