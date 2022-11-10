# The Summon Repository
Summon manages the application repository in a simple JSON file. This file has three locations: 
* `/etc/demon/apps_repo/`
* Within the Summon local repository (where you did `git clone ...`
* In this remote repository (GitHub)

The only one you should be concerned with is within `/etc/demon/apps_repo`. This is your local application repository and is referenced each time Summon is called upon.

## Application Info
You can list all applications:
```bash
python3 summon.py list-apps
```
You can list all applications within a single category:
```bash
python3 summon.py list-apps (CATEGORY)
```
Or you can list single applications:
```bash
python3 summon.py app-info (APPLICATION NAME)
```
Each method will also check the local install path (typically within `/redteam` somewhere) for remote updates. 