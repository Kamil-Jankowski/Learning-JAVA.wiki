## JetBrains Academy: Polymorphism

**Publication and its subclasses:**

_You are given four classes — `Publication`, `Newspaper`, `Article` and `Announcement`. You need to override methods `getType()` and `getDetails()` in classes inherited from the class Publication._

_Then you need to implement `getInfo()` in the class Publication using `getType()` and `getDetails()`. The method should return a String with a type of publication in the first place, then details in round brackets and the title after a colon. Examples are shown below:_

_**Sample Input 1:**_<br>
_`Publication; The new era`_<br>
_**Sample Output 1:**_<br>
`Publication: The new era`

_**Sample Input 2:**_<br>
_`Newspaper; Football results; Sport news`_<br>
_**Sample Output 2:**_<br>
`Newspaper (source - Sport news): Football results`

_**Sample Input 3:**_<br>
_`Article; Why the Sun is hot; Dr James Smith`_<br>
_**Sample Output 3:**_<br>
`Article (author - Dr James Smith): Why the Sun is hot`

_**Sample Input 4:**_<br>
_`Announcement; Will sell a house; 30`_<br>
_**Sample Output 4:**_<br>
`Announcement (days to expire - 30): Will sell a house`
```java
class Publication {

    private String title;

    public Publication(String title) {
        this.title = title;
    }

    public final String getInfo() {
        return this.getType() + this.getDetails();
    }

    public String getType() {
        return "Publication";
    }

    public String getDetails() {
        return ": " + title;
    }
}

class Newspaper extends Publication {

    private String source;

    public Newspaper(String title, String source) {
        super(title);
        this.source = source;
    }
    @ Override
    public String getType() {
        return "Newspaper";
    }
    @ Override
    public String getDetails() {
        return " (source - "+source+")" + super.getDetails();
    }
}

class Article extends Publication {

    private String author;

    public Article(String title, String author) {
        super(title);
        this.author = author;
    }
    @ Override
    public String getType() {
        return "Article";
    }
    @ Override
    public String getDetails() {
        return " (author - "+author+")" + super.getDetails();
    }
}

class Announcement extends Publication {

    private int daysToExpire;

    public Announcement(String title, int daysToExpire) {
        super(title);
        this.daysToExpire = daysToExpire;
    }
    @ Override
    public String getType() {
        return "Announcement";
    }
    @ Override
    public String getDetails() {
        return " (days to expire - "+daysToExpire+")" + super.getDetails();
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