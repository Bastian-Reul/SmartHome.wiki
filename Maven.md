Maven ist irgendwie ein Tool um Bibliotheken in eigene Projekte einzubinden. Im Hausbus Projekt werden die Maven Bibliotheken
* Pahoo (für die MQTT Bibliotheken verwendet. Zuerst hierbei die Serverseitigen Java Applications)
* JACKSON (um Objekte in JSON Strings zu verwandeln um sie in MQTT Topics zu schreiben und wieder zurück)


Als erstes Eclipse starten. Dann File -> New -> Other

![File -> New -> Other](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%201.png)

Danach "Maven Project" auswählen

![Select a Wizard -> Maven -> Maven Project](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%202.png)

Die Standard Einstellungen können beigelassen werden. Weiter mit "Next"

![Mit Standardeinstllungen auf "Next"](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%203.png)

Das Standard Projekt quickstart sollte ausgewählt sein. Danach auf "Next"
![Artifact Id = maven-archetype-quickstart, danach auf "Next"](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%204.png)

Danach einen Namen vergeben. Mit einem klick auf Finish wird eurer Maven Projekt angelegt.
![Artifact Id: einen Namen wählen, danach auf "Next"](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%205.png)

Jetzt kann man einstellen, wo die "fremden" Bibliotheken heruntergeladen werden sollen, die man in seinem Projekt benutzen möchte.
Hierfür ein Doppelklick im Projektbaum auf die Datei pom.xml (1), und einen weiteren Klick auf den Reiter pom.xml (2)
![Im Package Explorer auf den grade vergebenen Artifact ID Namen klicken, und auf pom.xml. Danach im aufgehenden Fenster auf den Reiter pom.xml](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%206.png)

Hier werden jetzt die "Links" eingetragen, bei denen sich Eclipse die Bibliotheken herunterladen kann.
Für dieses Smart Home Projekt sind das erstmal die Bibliotheken für Pahoo und Jackson. Diese Informationen werden als "Dependencies" in das pom.xml eingetragen: (wobei die erste dependency "junit" schon voreingetragen war.

```xml
  <dependencies>  
    <dependency>  
      <groupId>junit</groupId>  
      <artifactId>junit</artifactId>  
      <version>3.8.1</version>  
      <scope>test</scope>
    </dependency>
        <dependency>
        <groupId>org.eclipse.paho</groupId>
        <artifactId>org.eclipse.paho.client.mqttv3</artifactId>
        <version>1.2.0</version>
    </dependency>
	<!-- https://mvnrepository.com/artifact/com.fasterxml.jackson.core/jackson-databind -->
	<dependency>
    	<groupId>com.fasterxml.jackson.core</groupId>
    	<artifactId>jackson-databind</artifactId>
    	<version>2.9.8</version>
	</dependency>
  </dependencies>
```

Eingefügt in die pom.xml sieht das in Eclipse wie folgt aus:
![mit dem obigen Code versehene pom.xml](https://github.com/Bastian-Reul/SmartHome/blob/master/Bilder/Eclipse/Maven%20Projekt%20Anlegen%207.png)
