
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