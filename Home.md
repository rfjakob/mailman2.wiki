### Texte in /etc/mailman/de

Datei | Wird verwendet bei
------- | -----
`verify.txt` | Selbst eintragen über öffentliches Webinterface
`invite.txt` | Mass-Invite über Admin Webinterface

### Einstellungen im Webinterface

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

### subscribe.html
```html
<!-- lownoise -->
<html>
<head><title>Anmeldung für <MM-List-Name></title></head>
<body>
<h1>Anmeldung für <MM-List-Name></h1>
Eine Bestätigungs-Email wurde an Sie versandt.
Klicken Sie auf den Link in dieser Email um die Anmeldung abzuschließen.
</body>
</html>
```

### Footer
```
_______________________________________________
%(list_name)s Mailingliste von https://www.slp.at/
Abmelden: %(user_optionsurl)s?token=%(user_password)s
```