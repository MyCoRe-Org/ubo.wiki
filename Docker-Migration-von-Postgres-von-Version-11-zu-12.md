## Migration von Postgres 11->12

Zuerst muss ein Backup der Datenbank gemacht werden:

```
  docker-compose exec ubo-db pg_dump -c postgresql://NUTZER:PASSWORT@localhost:5432/DATENBANK > pg.backup.psql
```

Achtung: Die Daten aus der URL und der Service-Name sind der .env-Datei und docker-compose.yml zu entnehmen. Localhost und der Port bleiben gleich!

Die Größe des backups prüfen:

```
ls -lah
-rw-r--r--  1 root     root     4,5M Mai 12 14:47 pg.backup.psql
```

Ist die Datei kleiner als 1K, dann enthält Sie vermutlich eine Fehlermeldung.

Jetzt sollte die Datenbank herunter gefahren werden und die Daten verschoben werden. 

(Achtung: die Pfade sind ggf. anders z.B. postgresql)

```
docker-compose stop
mv docker/postgres-data docker/postgres-data-bak
```

Alle Container entfernen, die Version in der docker-compose auf 12 stellen und den Datenbank Container neu erzeugen:

```
docker-compose down
vim docker-compose.yml
docker-compose up -d ubo-db
```

Warten bis die Datenbank neu gestartet ist und anschließen das Backup neu einspielen.

```
  docker-compose exec -T ubo-db psql -d postgresql://pguser:password@localhost:5432/ubo < pg.backup.psql
```

Eine Liste von SQL-Kommandos läuft ab.

Die Anwendung neu starten und schauen ob die Anwendung noch ganz ist:

```
docker-compose up -d
```

# Update UBO-Docker

Die Anwendung sollte herunter gefahren werden und die Container entfernt werden:

```
docker-compose down
```

Die `docker-compose.yml` auf den Server muss gegen die Variante `docker-compose.prod.yml` aus dem Git-Repository getauscht werden. Der Name sollte, aber weiterhin docker-compose.yml lauten.

Anschließend muss die `.env` Datei folgendermaßen angepasst werden:  
1\. Folgende Parameter müssen hinzugefügt werden:

```
APP_XMS=1024m
APP_XMX=1024m
NAME=ubo
```

 2\. Die Variable `APP_LOG`muss in `APP_LOGS` umbenannt werden

In bestimmten Anwendungen war eine Datenbank konfiguriert in der docker-compose.yml, diese muss ggf. in den environment Variablen `POSTGRES_DB` und `JDBC_URL` in der docker-compose.yml wieder angepasst werden.

Jetzt sollte das SOLR-Verzeichniss gelöscht werden, damit die Kerne beim Hochfahren neu erstellt werden. 

Nicht vergessen jetzt die Lib der Anwendung z.B. ubo-koeln.jar gegen die 2022 Variante auszutauschen.

Jetzt kann die Anwendung wieder hochgefahren werden:

```
docker-compose up
```

Die Kerne sollten per Web-CLI neu Konfiguriert und Indexiert werden.

Anschließend sollte geprüft werden ob mit der Anwendung alles ok ist.

Jetzt sollte man die Anwendung wieder beenden strg+c und anschließend als demon neu starten:

```
docker-compose up -d
```