# ezProjekt · descàrregues

Aquí només hi ha el que es baixa d'ezProjekt: els instal·ladors i el que la web llegeix. El codi és en un altre repositori,
privat. La web és [ezprojekt.com](https://ezprojekt.com).

## Què hi ha i on es serveix

| Què | On és | Adreça pública |
| --- | --- | --- |
| Instal·ladors (Windows, Mac, Linux) i els `latest*.yml` de l'actualització automàtica | [Releases](../../releases), una per versió, amb l'etiqueta `vX.Y.Z` o `vX.Y.Z-beta.N` (pre-release) | `https://github.com/gerardtristan/ezprojekt-descarregues/releases/download/vX.Y.Z/<fitxer>` |
| `versions.json`: la llista de versions que mostra el botó de descàrrega | aquesta branca `main` | `https://downloads.ezprojekt.com/versions.json` |
| Vídeos de la pàgina d'inici (nom amb empremta) | `media/` d'aquesta branca | `https://downloads.ezprojekt.com/media/<nom>` |

`downloads.ezprojekt.com` és GitHub Pages d'aquest repositori (fitxer `CNAME`), amb el DNS a Cloudflare **en gris** (només
DNS), perquè els bloquejos de LaLiga a les IP de Cloudflare no l'afectin. Les Releases es baixen de GitHub directament.

## Publicar una versió

1. Construeix els instal·ladors al repositori del codi (electron-builder).
2. Crea una Release aquí amb l'etiqueta `vX.Y.Z` (beta: `vX.Y.Z-beta.N`, marcada com a pre-release) i puja-hi els
   instal·ladors i els `latest.yml`, `latest-mac.yml` i `latest-linux.yml` (o `beta*.yml`).
3. Afegeix la versió al principi de `versions.json`, amb l'adreça de cada fitxer a les Releases, la mida en bytes i el
   `sha512`, i fes commit a `main`. La web la mostra en pocs minuts.

Format de `versions.json` (el comprova `web/js/download.js` al repositori del codi):

```json
{
  "versions": [
    {
      "version": "1.0.0",
      "date": "2026-12-07",
      "channel": "stable",
      "notes": ["Primera versió"],
      "files": [
        {
          "platform": "windows", "arch": "x64", "kind": "exe",
          "name": "ezProjekt-Setup-1.0.0.exe",
          "url": "https://github.com/gerardtristan/ezprojekt-descarregues/releases/download/v1.0.0/ezProjekt-Setup-1.0.0.exe",
          "size": 98412544, "sha512": "…"
        }
      ]
    }
  ]
}
```

`platform`: `windows`, `mac` o `linux`. `arch`: `x64`, `arm64` o `universal`. `kind`: `exe`, `dmg`, `appimage` o `deb`.
`channel`: `stable` o `beta`. La web descarta qualsevol fitxer amb una adreça que no sigui d'aquest repositori o de
`downloads.ezprojekt.com`.

## Actualització automàtica de l'app

electron-builder amb `publish: { provider: github, owner: gerardtristan, repo: ezprojekt-descarregues }`: electron-updater
llegeix els `latest*.yml` de l'última Release (les beta, de les pre-release). Com que el repositori és públic, l'app no
necessita cap clau per baixar-les.
