# Umgebungsvariablen

Damit das Back-End voll funktionsfähig wird, müssen bestimmte Einstellung vor dem ersten Start vorgenommen werden.
Diese Einstellungen beschränken sich im Moment ausschließlich auf Datenbankaspekte und erfolgen über Umgebungsvariablen (auch PATH Variables genannt).

## SAC19_MYSQL_HOST
Über diese Variable kann der MySQL Datenbank Host eingestellt werden.
Die Variable muss dabei folgendes Format einhalten:
```url
jdbc:mysql://<IP>/<DATENBANK>?&autoReconnect=true&useUnicode=yes&characterEncoding=UTF-8&characterSetResults=UTF-8
```

## SAC19_MYSQL_USER
Der Datenbankbenutzer wird hiermit konfiguriert.

## SAC19_MYSQL_PASSWORD
Der Passwort für den Datenbankbenutzer.

**ACHTUNG:** diese Einstellung wurde **nicht** mit dem MySQL Authentication Plugin `sha256_password` getestet.
Alle Tests beschränkten sich auf normale Passwörter und dem Authentication Plugin `mysql_native_password`!

## TZ
Über diese Variable lässt sich die Zeitzone innerhalb des Docker-Containers konfigurieren. Dies ist sehr wichtig, da viele Datumselemente im Front-End von der API bezogen werden.

Beispiel: `Europe/Berlin`