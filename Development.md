## Workflow
Traverse into a directory of your choice (e.g. `/var/www/pandaac`) and run the following bash command to setup pandaac in a development workflow.

> Please note that this is only intended for contributors and not server owners. Server owners should refer to the [README](https://github.com/pandaac/pandaac#installation).

```bash
composer clear-cache \
; composer create-project pandaac/pandaac www dev-apolune --prefer-source \
; ln -s www/vendor/pandaac/apolune apolune \
; ln -s www/vendor/pandaac/theme-tibia theme-tibia
```

Once done, you'll have a folder structure that looks like this;
```
/var/www/pandaac
    /apolune
    /theme-tibia
    /www
```

> It is important to note that you must commit any of your changes to the `apolune` and `theme-tibia` repositories before ever running the `composer update` command. Otherwise you are very likely to lose your changes.