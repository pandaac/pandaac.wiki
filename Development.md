## Apolune Workflow
Traverse into a directory of your choice (e.g. `/var/www`) and run the following bash command to setup pandaac in a development workflow.

> Please note that this is only intended for contributors and not server owners. Server owners should refer to the [README](https://github.com/pandaac/pandaac#installation).

```bash
composer create-project pandaac/pandaac . dev-apolune \
; git clone git@github.com:pandaac/apolune.git ../apolune \
; rm -r vendor/pandaac/apolune \
; ln -s ../../../apolune vendor/pandaac/apolune \
; git clone git@github.com:pandaac/theme-tibia.git ../theme-tibia \
; rm -r vendor/pandaac/theme-tibia \
; ln -s ../../../theme-tibia vendor/pandaac/theme-tibia
```