
> **Fork personnel de [ThePorgs/Exegol-images](https://github.com/ThePorgs/Exegol-images)**
> Branche `fix/all-build-fixes` : tous les correctifs pour builder l'image `full` sur Windows WSL2 (Debian 12, AMD64).

---

# Exegol images - Build fixes

## Environnement

- **OS :** Windows 11 + WSL2 Debian 12 (Bookworm) AMD64
- **Docker :** Docker Desktop for Windows (intégré WSL2)
- **Exegol CLI :** v5.1.9 (`~/.local/bin/exegol`)
- **Image buildée :** `myexegol-full` (profil `full`, 16 GB)

## Comment builder

```bash
# Cloner ce fork
git clone git@github.com:Raterfy/Exegol-images.git ~/Documents/cybersecurity/Exegol-images
cd ~/Documents/cybersecurity/Exegol-images
git checkout fix/all-build-fixes

# Builder l'image (environ 2h)
exegol build myexegol-full full --build-path ~/Documents/cybersecurity/Exegol-images --build-log /tmp/exegol-build.log -v
```

## Comment utiliser

```bash
# Lancer un container
exegol start ctf myexegol-full

# Avec un workspace
exegol start ctf myexegol-full -w ~/Documents/cybersecurity/ctf

# Avec VPN HackTheBox
exegol start ctf myexegol-full --vpn ~/Documents/cybersecurity/htb/htbvpn/machines_eu-6.ovpn

# Avec ports exposés (Docker Desktop n'a pas de host network)
exegol start ctf myexegol-full -p 8080 -p 4444

# Combo
exegol start ctf myexegol-full -w ~/Documents/cybersecurity/ctf --vpn ~/Documents/cybersecurity/htb/htbvpn/machines_eu-6.ovpn -p 8080 -p 4444
```

## Outils commentés (cassés au build)

| Outil | Fichier | Raison |
|---|---|---|
| `mdcat` | `package_base.sh` | Crash au build |
| `rsactftool` | `package_crypto.sh` | Crash au build |
| `weevely` | `package_most_used.sh` | Crash au build |
| `dirsearch` | `package_web.sh` | Crash au build |
| `patator` | `package_web.sh` | Crash au build |
| `rustscan` | `package_network.sh` | Crash au build |
| `amass` | `package_web.sh` | v5 requiert libpostal (indisponible Debian 12 slim) |
| `soapui` | `package_web.sh` | Pas de binaire Linux sur GitHub releases (404) |
| `gopherus` | `package_web.sh` | Python 2 only (couvert par `ssrfmap`) |
| `nosqlmap` | `package_web.sh` | Python 2 only |
| `clusterd` | `package_web.sh` | Python 2 only (couvert par `tomcatwardeployer`) |
| `simplyemail` | `package_osint.sh` | Python 2 only (BeautifulSoup 3.2.1) |
| `volatility2` | `package_forensic.sh` | Python 2 only (`volatility3` est installé) |
| `smali` | `package_mobile.sh` | Pas de jar exécutable (GitHub 0 assets, Maven = library jar) |
| `bloodhound-ce` | `package_ad.sh` | `yarn build` crash : `crypto is not defined` (Node.js trop ancien) |

## Outils corrigés

| Outil | Fichier | Correction |
|---|---|---|
| `httpmethods` | `package_web.sh` | `pipx install` au lieu de venv+requirements.txt |
| `autorecon` | `package_network.sh` | URL `Tib3rius/AutoRecon` -> `AutoRecon/AutoRecon` |
| `lnkup` | `package_ad.sh` | `python2/pip2` -> `python3/pip3` |

## Notes

- **Cache Docker :** Modifier un fichier dans `sources/install/` invalide le cache Docker pour TOUS les packages (le `COPY` du Dockerfile copie tout d'un coup). Faire toutes les modifs avant de lancer le build.
- **GitHub API rate limit :** 60 req/h sans auth. `asdf` et `java11` peuvent échouer si le rate limit est atteint. Relancer le build suffit en général.
- **Docker Desktop host network :** Pas disponible sur Windows. Utiliser `--port` pour exposer les ports nécessaires.
