# Radio 42 Server — Playbook Ansible

Dépôt local du playbook **Radio 42 Server**, prêt pour le catalogue [wp-package-installator-playbooks](https://github.com/elestranobaron/wp-package-installator-playbooks).

## Structure

```text
tananananana/
├── README.md                          ← ce fichier
├── dist/
│   └── radio42-server-playbook.zip    ← archive à partager (dossier radio42-server/)
└── playbooks/
    └── radio42-server/                ← à copier tel quel dans le fork du catalogue
        ├── info.json                  ← métadonnées Package Installator
        ├── main.yml                   ← playbook Ansible
        ├── README.md                  ← doc technique du playbook
        ├── templates/                 ← configs Jinja2 + docker-compose
        │   ├── docker-compose.yml.j2
        │   ├── icecast.xml.j2
        │   ├── mpd.conf.j2
        │   ├── radio.liq.j2
        │   └── radio42.service.j2
        └── files/                     ← fichiers copiés tels quels par Ansible
            ├── Dockerfile.api
            ├── radio_api.py
            └── requirements.api.txt
```

## Intégration au catalogue (PR)

1. Fork `elestranobaron/wp-package-installator-playbooks`
2. Cloner ton fork, créer une branche : `git checkout -b add/radio42-server`
3. Copier le dossier `playbooks/radio42-server/` de ce dépôt dans `playbooks/` du fork
4. Commit, push, Pull Request vers `main`

Le workflow GitHub du catalogue régénère `manifest.json` à partir des `info.json` uniquement.

## Test local (sans Package Installator)

```bash
cd playbooks/radio42-server
ansible-playbook main.yml -i "votre-serveur," \
  -e icecast_source_password='...' \
  -e icecast_admin_password='...' \
  -e api_secret_key='...'
```

## Archive de distribution

`dist/radio42-server-playbook.zip` contient uniquement le dossier `radio42-server/`.  
Après décompression, placez-le dans `playbooks/` du catalogue — **ne pas** mélanger avec d’anciens exports plats (`main.yml` + `radio_api.py` à la racine d’un zip).

## Compléments WordPress

- Lecteur public : [Simple Radio Forty Two](https://wordpress.org/plugins/simple-radio-forty-two/)
- Centre de contrôle (à venir) : plugin Radio Control Center → API sur le port `api_port`
