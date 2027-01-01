# evcc Optimizer (lokal)

Diese App führt das offizielle Docker-Image [`evcc/optimizer`](https://hub.docker.com/r/evcc/optimizer) isoliert und lokal auf deiner Home-Assistant-Instanz aus (interner Port `7050`, standardmäßig nicht im LAN freigegeben → Sicherheitsbewertung **7 / 8**).

## Einrichtung im evcc-Add-on

1. Starte diese App und prüfe im Protokoll, dass `Listening at: http://0.0.0.0:7050` erscheint.
2. Lies auf der **Info**-Seite dieser App den angezeigten **Hostname** ab (Format `<repo-hash>-evcc-optimizer`).
3. Öffne **Einstellungen → Apps → evcc → Konfiguration** und setze `OPTIMIZER_URI` auf:
   ```
   http://<hostname>:7050
   ```
   *(Optional: Wenn du stattdessen `http://localhost:7050` verwenden möchtest, trage im Tab **Netzwerk** dieser App beim Port `7050/tcp` den Host-Port `7050` ein.)*
4. Speichere und starte das **evcc**-Add-on neu.

## Prüfung

Im evcc-State (`/api/state`) sollte anschließend `"optimizerSelfHosted": true` erscheinen, und im Protokoll dieser App tauchen erfolgreiche `POST /optimize/charge-schedule 200`-Aufrufe auf.
