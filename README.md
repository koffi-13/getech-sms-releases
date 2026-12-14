# getech-sms-releases — Canal de distribution des applications GeTech-SMS

Dépôt **public** dédié à la distribution des applications GeTech-SMS :
les binaires (zip Windows desktop, APK Android) et le manifeste de mise à
jour y sont publiés en **releases**, accessibles par des URLs anonymes
fixes — sans token, sans coût, pour les clients comme pour le hub.

> Pattern éprouvé du dépôt `edukraft-releases`. Architecture complète :
> `docs/UPDATES_ARCHITECTURE.md` du dépôt `getech-sms-desktop`.

## URLs stables

| Ressource | URL |
|---|---|
| Manifeste (dernière version **stable**) | https://github.com/koffi-13/getech-sms-releases/releases/latest/download/manifest.json |
| Zip Windows (exemple v1.3.0) | https://github.com/koffi-13/getech-sms-releases/releases/download/v1.3.0/getech-sms-windows.zip |
| APK Android (exemple v1.3.0) | https://github.com/koffi-13/getech-sms-releases/releases/download/v1.3.0/getech-sms-android.apk |

L'URL `releases/latest/download/manifest.json` ne résout que la dernière
release **stable** : les RC (canal `rc`, marquées `prerelease`) ne sont
jamais servies aux clients suivant le canal stable.

## Schéma du manifeste (v1)

```json
{
  "schema_version": 1,
  "product": "getech-sms",
  "version": "1.3.0",
  "min_version": "1.0.0",
  "channel": "stable",
  "published_at": "2026-12-14T12:00:00Z",
  "changelog": ["…", "…"],
  "platforms": {
    "windows_x64": {
      "url": "https://github.com/koffi-13/getech-sms-releases/releases/download/v1.3.0/getech-sms-windows.zip",
      "size": 146975330,
      "sha256": "<empreinte SHA-256 vérifiée par le client avant toute exécution>",
      "format": "zip",
      "kind": "pyinstaller-dir"
    },
    "android_apk": {
      "url": "…/getech-sms-android.apk",
      "size": 28000000,
      "sha256": "…",
      "format": "apk",
      "versionCode": 11
    }
  }
}
```

## Comment publier une version ?

La publication est **automatisée** depuis le dépôt privé
`getech-sms-desktop` (workflow `release.yml`, déclenchement manuel après
relecture de la release draft) — elle utilise le script
`scripts/publish_release.py publish --from-release` qui :

1. télécharge le zip et le changelog de la release privée du tag ;
2. calcule taille et empreinte SHA-256 ;
3. régénère le manifeste avec le vrai changelog ;
4. crée (ou met à jour) la release publique et téléverse
   `getech-sms-windows.zip` + `manifest.json` (+ l'APK si présent).

Aucun fichier n'est committé dans ce dépôt : tout vit dans les **assets
de release** (les assets ne comptent pas dans le quota d'artefacts et ne
consomment aucun quota de stockage de code).

## Vérifier un téléchargement

```powershell
# PowerShell
Get-FileHash .\getech-sms-windows.zip -Algorithm SHA256
```

Comparez avec l'empreinte `sha256` du manifeste — l'application desktop
effectue cette vérification automatiquement avant toute installation.

## Sécurité

- Ce dépôt ne contient **aucun code source** ni aucun secret : uniquement
  ce README et les assets de release.
- Les clients n'ont **besoin d'aucun token** : les URLs sont anonymes.
- Le token de publication (`GETECH_RELEASES_TOKEN`) vit uniquement dans
  les secrets GitHub Actions du dépôt `getech-sms-desktop`.
