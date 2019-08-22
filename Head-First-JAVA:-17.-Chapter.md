## Head First JAVA: 17. Chapter

### JWS

WelcomeJWS:
```java
package com.kj;

class WitajJWS{

    private String powitanie = "Witaj Kamil, to Twoj dzialajacy JWS";

    public static void main(String[] args) {
        WitajJWS aplikacjaPowitalna = new WitajJWS();
        aplikacjaPowitalna.uruchom();
    }

    public void uruchom(){
        System.out.println(powitanie);
    }

}
```
<br>

My app _JNLP_:
```xml
<?xml version="1.0" encoding="UTF-8" ?>

<jnlp spec="0.2.1.0" codebase="http://127.0.0.1/63342/17/" href="MojaAplikacja.jnlp">

    <information>
        <title>Aplikacja Kamila</title>
        <vendor>Bardzo sprytni</vendor>
        <homepage href="MojaAppJWS.html" />
        <description>Demonstracja technologii Java Web Start</description>
        <icon href="appkamila.gif" />
        <offline-allowed />
    </information>

    <resources>
        <j2se version="1.3+" />
        <jar href="AplikacjaJWS.jar" />
    </resources>

    <application-desc main-class="WitajJWS" />
</jnlp>
```
<br>

My app JWS _html_:
```html
<HTML>
    <BODY>
        <content-type fileExtension=".jnlp" mimeType="application/x-java-jnlp-file">
            <a href="MojaAplikacja.jnlp">Uruchom moja aplikacje</a>
        </content-type>
    </BODY>
</HTML>
```
<br>

manifest:
```txt
Main-Class: com.kj.WitajJWS
```
***