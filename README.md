# RUSHLINE

Downhill-Laufspiel im Browser. Alles steckt in `index.html`.

- Story: 15 Level
- Freie Strecken mit Strecken-Code und Bestzeiten
- Rennen mit bis zu 4 Spielern (Raumcode, direkte Verbindung über PeerJS)

## Online-Rangliste einrichten

Ohne Datenbank speichert das Spiel Bestzeiten nur lokal.

1. In der Firebase Console ein Projekt mit **Realtime Database** anlegen.
2. Unter *Regeln* eintragen:

```json
{"rules":{"rushline":{"boards":{"$track":{".read":true,"$uid":{".write":true,
".validate":"newData.hasChildren(['n','t']) && newData.child('n').isString() && newData.child('n').val().length<=16 && newData.child('t').isNumber() && newData.child('t').val()>10 && newData.child('t').val()<3600"}}}}}}
```

3. Die Datenbank-URL in `index.html` bei `ONLINE` als `db` eintragen.

Die Zeiten werden im Browser gemessen und lassen sich fälschen.
