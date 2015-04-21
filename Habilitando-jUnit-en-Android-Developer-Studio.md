# Habilitando jUnit en Android Developer Studio

Existe un conflicto entre la plataforma de pruebas que se incluye en el SDK de **Android Developer Studio** (no he confirmado en Intellij Idea) y el framework de pruebas **jUnit4**.

##Conflicto

Al parecer el estandar actual de pruebas de Android SDK funciona con jUnit 3 y al tratar de ejecutar pruebas con la configuración actual es posible que nos consigamos con el siguiente mensaje de error:

>!!! JUnit version 3.8 or later expected:
>
>java.lang.RuntimeException: Stub!
>    at junit.runner.BaseTestRunner.<init>(BaseTestRunner.java:5)
>    at junit.textui.TestRunner.<init>(TestRunner.java:54)
>    at junit.textui.TestRunner.<init>(TestRunner.java:48)
>    at junit.textui.TestRunner.<init>(TestRunner.java:41)    
>    ...

Ignorando que hemos declarado jUnit 4 en nuestros build.gradle

##Solucion

Por ahora la solucion que me ha sido efectiva es modificar el archivo .iml de nuestro proyecto de manera que la linea que define la dependencia en la libreria jUnit preceda a la declaracion de dependencia al JDK heredado.

Es decir, cambiar de algo como esto:
```xml
<orderEntry type="jdk" jdkName="1.8" jdkType="JavaSDK" />
<orderEntry type="sourceFolder" forTests="false" />
<orderEntry type="module" module-name="fermat-pip-api" exported="" />
<orderEntry type="library" exported="" scope="TEST" name="junit-4.11" level="project" />
<orderEntry type="library" exported="" scope="TEST" name="hamcrest-core-1.3" level="project" /> 
```

A esto:
```xml
<orderEntry type="library" exported="" scope="TEST" name="junit-4.11" level="project" />
<orderEntry type="jdk" jdkName="1.8" jdkType="JavaSDK" />
<orderEntry type="sourceFolder" forTests="false" />
<orderEntry type="module" module-name="fermat-pip-api" exported="" />
<orderEntry type="library" exported="" scope="TEST" name="hamcrest-core-1.3" level="project" />
```

Luego de hacer esta modificacion, he podido realizar las pruebas sin mayor inconveniente, aunque segun investigue brevemente en linea esta solucion no es definitiva.

---
Jorge Gonzalez jorgeejgonzalez@gmail.com

