## JetBrains Academy: toString()

**Users as strings:**

_You are given a class named `User`. It has three string fields: `login`, `firstName`, `lastName`. Override the method `toString()` in the class to return string representations of users._

_The overridden method must return a string including all field-value pairs separated by commas._

_Here is an example: **"login=javagod,firstName=James,lastName=Gosling"**._
```java
class User {

    private String login;
    private String firstName;
    private String lastName;

    public User(String login, String firstName, String lastName) {
        this.login = login;
        this.firstName = firstName;
        this.lastName = lastName;
    }

    @Override
    public String toString(){
        return String.format("login=%s,firstName=%s,lastName=%s", login, firstName, lastName);
    }
}
```
***

**Task:**


```java

```
***

**Task:**


```java

```
***

**Task:**


```java

```
***