# evcc Optimizer – Home Assistant App (Add-on)

Home Assistant App-Repository für den offiziellen [evcc Optimizer](https://github.com/evcc-io/optimizer) (`evcc/optimizer` auf Docker Hub).

Eine tägliche GitHub Action prüft automatisch auf neue offizielle `evcc/optimizer`-Images und aktualisiert `build.yaml`, `config.yaml` und `CHANGELOG.md`. Dadurch meldet Home Assistant Updates nativ im Update-Center und unterstützt **Automatische Updates**.

Die App läuft ohne `host_network` und standardmäßig ohne freigegebenen Host-Port (Sicherheitsbewertung **7 / 8**).

## Installation in Home Assistant

1. [![Repository in Home Assistant hinzufügen](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2FTonno87%2Fhassio-evcc-optimizer)  
   *Oder manuell:* **Einstellungen → Apps (Add-ons) → App-Store → ⋮ → Repositories** → `https://github.com/Tonno87/hassio-evcc-optimizer` hinzufügen.
2. App **evcc Optimizer** installieren, **Bei Boot starten**, **Watchdog** und **Automatische Updates** aktivieren und starten.
3. Auf der **Info**-Seite der App den **Hostname** ablesen (`<repo-hash>-evcc-optimizer`) und im **evcc**-Add-on unter **Konfiguration** eintragen:
   ```yaml
   OPTIMIZER_URI: http://<hostname>:7050
   ```
   *(Alternativ im Tab **Netzwerk** der App den Host-Port `7050` freigeben und `http://localhost:7050` nutzen.)*
4. Das **evcc**-Add-on neu starten.
