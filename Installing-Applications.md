## Adding Tools
 To list tools:
 ```bash
 sudo python3 summon.py list-apps
 ```
 To list app info:
 ```bash
 sudo python3 summon.py app-info (APP_NAME)
 ```
 To install an application (single):
 ```bash
 sudo python3 summon.py install (APP_SHORT_NAME) # e.g.: eaphammer
 ```
 To install all applications:
 ```bash
 sudo python3 summon.py install all
 ```
 To select and choose apps to install you will have to update the repository in `/etc/demon/demon_apps.json` and set `add="True"` for each one. Then simply run:
 ```bash
 sudo python3 summon.py install add
 ```
 To use force (if an installation fails for any reason) use `--force` with any of the install commands listed above.