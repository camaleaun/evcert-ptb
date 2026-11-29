# The plugin's translations

`events-certificates-pt_BR.po` and `events-certificates-es_ES.po`: the translations of the Events Certificates plugin (the interface and the help texts), kept here so they are not only in a local site. The pt_BR follows the WordPress Brasil glossary (`../GLOSSARIO.md`). The texts the plugin gives to AI agents (the descriptions of its abilities) are in English only; the es_ES covers what shows on the plugin's pages and in the tutorial images.

Compile with `msgfmt` and `wp i18n make-php` / `make-json` into `wp-content/languages/plugins/`.
