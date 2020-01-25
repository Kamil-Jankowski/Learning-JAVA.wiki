## JetBrains Academy: Reflection basics

**Field count:**

_Implement `getNumberOfFieldsClassDeclares` method to count the number of fields declared in a class. You should count public, protected, default (package) access, and private fields, excluding inherited fields._
```java
/**
 Get number of fields class declares (the ones inherited should be excluded).
 */
class FieldGetter {

    public int getNumberOfFieldsClassDeclares(Class<?> clazz) {
        return clazz.getDeclaredFields().length;
    }

}
```
***

**Field count - 2:**

_Implement the `getNumberOfAccessibleFields` method to count the number of accessible public fields of the class or interface represented by the `clazz` object._
```java
/**
 Get number of accessible public fields for a given class.
 */
class FieldGetter {

    public int getNumberOfAccessibleFields(Class<?> clazz) {
        return clazz.getFields().length;
    }

}
```
***