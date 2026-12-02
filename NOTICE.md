# Software di terzi / Third-party software

Questo repository confeziona per Home Assistant software di altri, che resta con la sua licenza:

- **Nextcloud** (AGPL-3.0), tramite l'immagine `ghcr.io/alexbelgium/nextcloud_ocr` del progetto [alexbelgium/hassio-addons](https://github.com/alexbelgium/hassio-addons) (MIT, © alexbelgium). La configurazione dell'add-on `nextcloud/config.yaml` deriva da quel progetto ed è sotto la sua licenza MIT.
- **EuroOffice / ONLYOFFICE Document Server** (AGPL-3.0), immagine `ghcr.io/euro-office/documentserver`.

La licenza PolyForm Noncommercial e la licenza commerciale di Working With Web riguardano solo il codice scritto da Working With Web (per esempio `nextcloud/rootfs/etc/cont-init.d/99-onlyoffice-setup.sh`, `eurooffice/run.sh`, i Dockerfile e la documentazione).
