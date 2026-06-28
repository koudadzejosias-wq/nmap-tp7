Voici le contenu complet du fichier `README.md` réuni en un seul bloc de texte. Tu as juste à faire un copier-coller global dans ton fichier :

```markdown
# TP 7 : Scan de ports avancé avec Nmap

Ce dépôt contient les livrables du TP7 portant sur la découverte et l'analyse de cibles avec l'outil industriel **Nmap**.

## 1. Commandes utilisées
- **Scan de base (SYN Scan, Versions, OS) :**
  ```bash
  sudo nmap -sS -sV -O 127.0.0.1 -oN rapport_scan.txt -oX rapport_scan.xml

```

* **Scan avec le moteur de scripts (NSE - Vulnérabilités) :**
```bash
sudo nmap -sS -sV --script=default,vuln 127.0.0.1 -oN rapport_vuln.txt

```



## 2. Analyse de l'état des ports

Lors du scan de l'interface locale, le port suivant a été détecté ouvert :

* **Port 22/TCP** : Service `SSH` (Version `OpenSSH 10.2p1 Debian 5`).
* Les 999 autres ports testés sont à l'état **closed** (ils renvoient un paquet RST).

## 3. Exercice pratique maison : Scripting Engine (NSE)

En exécutant le script de catégorie `vuln`, le moteur NSE a détecté plusieurs failles de sécurité critiques sur le service OpenSSH activement déployé :

* **Vulnérabilités majeures découvertes :** CVE-2026-35414, CVE-2026-35386 et CVE-2026-35385.
* **Score de sévérité CVSS :** **8.1** (Élevé).
* **Description :** Ces failles affectent la version OpenSSH 10.2p1 installée et pourraient permettre à un attaquant distant d'exploiter le protocole ou de mener des actions malveillantes si le service n'est pas rapidement mis à jour ou durci.


