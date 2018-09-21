Parent class

```java
package com.ideatech;

import lombok.Data;

@Data
public class Parent {

    private String sameNameField = "parent";
}


```

```java
package com.ideatech;

import lombok.Data;

import java.lang.reflect.Field;

@Data
public class Child extends Parent {

    private String sameNameField = "child";

    public static void main(String[] args) throws Exception{
        Child child = new Child();
        System.out.println(child.getSameNameField());

        
        Parent childDefineAsParent = new Child();
        System.out.println(childDefineAsParent.getSameNameField());

        
        Field privateStringField =
                Parent.class.getDeclaredField("sameNameField");
        privateStringField.setAccessible(true);

        String fieldValue = (String) privateStringField.get(child);
        System.out.println(fieldValue);
    }
}

```

what will happen when execute main?

answer:

```
child
child
parent
```
Reference Read [Accessing private instance variables of parent from child class? ](https://stackoverflow.com/questions/822648/accessing-private-instance-variables-of-parent-from-child-class)

even though it's pretty awkward ^_^
