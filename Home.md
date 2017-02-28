To fully develop this fork , you need to make some change to the .git/config file in your repo.

Open that file and change related submodules with following:

```
[submodule "sql"]
	url = https://github.com/azerothcore/database-classic
[submodule "src/modules/SD3"]
	url = https://github.com/azerothcore/ScriptDev3.git
```
 