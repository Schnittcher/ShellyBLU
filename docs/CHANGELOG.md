# Changelog

## 08.12.2026 - Version 2.0.7

### Fixes
- Mehrere Gerätemodule konnten mit einem Fatal Error abstürzen, wenn ihr breiter Empfangsfilter auch MQTT-Nachrichten ohne JSON-Objekt als Payload durchließ (z. B. Verfügbarkeits-Meldungen): `ReceiveData()` prüft die empfangenen Daten jetzt vor der Weiterverarbeitung.
- Shelly BLU Configurator: Das Attribut `Devices` wurde in `ApplyChanges()` statt, wie vom SDK vorgeschrieben, in `Create()` registriert. Dadurch konnte es während eines Modul-Updates fehlen und `ReceiveData()` mit einem Fatal Error abstürzen.

## 08.12.2026 - Version 2.0.6

### Fixes
- Mehrere Gerätemodule (u. a. DoorWindow, Motion, Motion ZB, Ecowitt WS90, HT-Varianten, Button- und Fernbedienungsmodule) registrierten Variablen mit ungültigen Darstellungs-Parametern (`OPTIONS`/`INTERVALS` mit dem Unterparameter `Icon` statt `IconValue` bzw. `Color` statt `ColorValue`, dem für diese Darstellung nicht definierten `STEP_SIZE` sowie `PERCENTAGE` bei einer Textvariable). Das führte zu Warnungen und dazu, dass Symcon die Schnittstellen-Instanz dieser Geräte nicht zuverlässig erstellen konnte ("InstanceInterface is not available").

## 07.12.2026 - Version 2.0.5

### Fixes
- Konfigurationsformular konnte weiterhin nicht laden, wenn eine andere Shelly-BLU-Geräteinstanz ihre Eigenschaften nicht liefern konnte: Die dabei entstehende PHP-Warnung wurde ausgegeben und machte die Antwort ungültig.

## 07.12.2026 - Version 2.0.4

### Fixes
- Konfigurationsformular stürzte ab, wenn eine andere Shelly-BLU-Geräteinstanz nicht geladen werden konnte (Klassennamen-Kollision zwischen Shelly BLU Motion und Shelly BLU Motion ZB).
