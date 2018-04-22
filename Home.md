### Einstellungen im Webinterface:

| Setting | Value |
| ------- | ----- |
Einen Willkommensgruss an neue Abonnenten senden? | Nein
Abschiedsgruss an Mitglieder senden, die eine Liste abbestellen? | Nein

### Einstellungen in mm_cfg.py
```bash
# Die User haben X Tage Zeit auf den Bestätigungslink
# zu klicken. Default = 3 Tage ist ein bisschen kurz.
PENDING_REQUEST_LIFE = days(30)
```