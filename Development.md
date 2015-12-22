## Apolune Workflow
Traverse into a directory of your choice (e.g. `/var/www/pandaac`) and run the following bash command to setup pandaac in a development workflow.

> Please note that this is only intended for contributors and not server owners. Server owners should refer to the [README](https://github.com/pandaac/pandaac#installation).

```bash
composer clear-cache \
; composer create-project pandaac/pandaac www dev-apolune --prefer-source \
; ln -s www/vendor/pandaac/apolune apolune \
; ln -s www/vendor/pandaac/theme-tibia theme-tibia
```