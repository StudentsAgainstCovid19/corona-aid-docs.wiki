# Installation der Software

## Back-End
### Voraussetzungen

* Java 11
* Eine MySQL Datenbank
* **Empfohlen:** Docker
* **Empfohlen:** Proxy, über den man sich per HTTPS verbinden kann, da sich die API selbst im Moment nicht mit SSL konfigurieren lässt

### Mit Docker (Empfohlen)

Zuerst muss das Docker Image von GitHub Packages heruntergeladen werden.
Um die aktuellste Version herunterzuladen kann statt einer spezifischen Version `latest` verwendet werden.

```bash
docker pull docker.pkg.github.com/studentsagainstcovid19/corona-aid-api/corona-aid:<version>
```

Als nächstes kann der Container mit entsprechenden [Umgebungsvariablen](https://github.com/StudentsAgainstCovid19/corona-aid-docs/wiki/Backend-Umgebungsvariablen) und Port-Mappings gestartet werden.
Die API selbst startet innerhalb des Docker Containers auf Port `8080`.

```bash
docker run -p <PORT>:8080 --name sac19_backend -e "SAC19_MYSQL_HOST=<HOST>" -e "SAC19_MYSQL_USER=api" -e "SAC19_MYSQL_PASSWORD=1234" docker.pkg.github.com/studentsagainstcovid19/corona-aid-api/corona-aid:<VERSION>
```

### Ohne Docker
#### Voraussetzungen

* Kotlin Compiler (Version 1.3.72 oder höher)
* Maven

Bevor das Projekt kompiliert werden kann, muss die Repository geklont werden.

```bash
git clone https://github.com/StudentsAgainstCovid19/corona-aid/
```

Anschließend mit einem Terminal in den heruntergeladenen Ordner navigieren und folgenden Befehl ausführen:

```bash
mvn package -DskipTests
```

Eine ausführbare `jar` Datei befindet sich nun im Ordner `./target`. Die Datei selbst trägt standartmäßig den Namen `api.jar`
Diese Datei kann nun auf jeden beliebigen Host deployed werden

## Front-End
### Voraussetzungen

* Webserver mit Support für HTTP 1.1 oder höher
* **Empfohlen:** Docker

### Mit Docker (Empfohlen)
Wie auch bei der API muss die SSL Unterstützung im Moment manuell konfiguriert werden.

Zuerst das Image herunterladen:
```bash
docker pull docker.pkg.github.com/studentsagainstcovid19/corona-aid/corona-aid-frontend:<VERSION>
```

Danach den Container starten:
```bash
docker run -p <PORT>:80 --name sac19_frontend docker.pkg.github.com/studentsagainstcovid19/corona-aid/corona-aid-frontend:<VERSION>
```

### Ohne Docker
Möchte man auf Tools wie z.B. Docker verzichten, ist dies natürlich auch problemlos möglich.

Als erstes muss die Git Repository geklont werden.
```bash
git clone https://github.com/StudentsAgainstCovid19/corona-aid/
```
Für das Front-End relevent sind nur die Dateien im `./src` Ordner.
Der Inhalt dieses Ordners wird nun in das jeweilige Verzeichnis auf dem Webserver kopiert.

```bash
cp -r ./src /var/www/html/corona-aid
```