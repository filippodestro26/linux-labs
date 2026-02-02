# Lab 1 — User & Group Management
## Comandi eseguiti

Questo file raccoglie tutti i comandi eseguiti sulla VM Linux
durante il laboratorio, con una breve spiegazione del loro utilizzo.

---

## Aggiornamento del sistema

```bash
sudo apt update
sudo apt upgrade
```
Aggiornamento dei pacchetti di sistema prima di iniziare le attività di configurazione.

### Verifica privilegi amministrativi

```bash
sudo whoami
```
Verifica che l’utente corrente disponga dei privilegi di amministratore (sudo).

### Raccolta informazioni di sistema

```bash
cat /etc/os-release
uname -r
ip -br a
```

Comandi utilizzati per identificare:

- distribuzione Linux
- versione del kernel
- stato delle interfacce di rete

### Gestione utenti e gruppi

```bash
sudo groupadd helpdesk
sudo groupadd dev
sudo groupadd shared
```

Creazione dei gruppi di lavoro.

```bash
sudo useradd -m -s /bin/bash mario
sudo useradd -m -s /bin/bash anna
sudo useradd -m -s /bin/bash guest1
```

Creazione degli utenti locali con home directory.

```bash
sudo passwd mario
sudo passwd anna
sudo passwd guest1
```

Impostazione delle password per gli utenti.

```bash
sudo usermod -aG helpdesk mario
sudo usermod -aG dev anna
```

Assegnazione degli utenti ai gruppi funzionali.

### Configurazione sudo selettivo

```bash
sudo usermod -aG sudo mario
```

Concessione dei privilegi sudo solo all’utente mario.

```bash
su - mario
sudo whoami
```

Verifica dell’accesso sudo.

### Cartella condivisa e permessi

```bash
sudo mkdir -p /srv/shared
sudo chown root:shared /srv/shared
sudo chmod 2770 /srv/shared
```

Creazione di una directory condivisa con setgid per l’ereditarietà del gruppo.


```bash
sudo usermod -aG shared mario
sudo usermod -aG shared anna
```

Aggiunta degli utenti autorizzati al gruppo shared.

```bash
su - mario
touch /srv/shared/file_mario.txt

```

Test di scrittura con utente autorizzato

```bash
su - anna
echo "ciao da anna" >> /srv/shared/file_mario.txt
```

Test di scrittura con secondo utente autorizzato.

```bash
su - guest1
ls /srv/shared
```

Test di accesso negato per utente non autorizzato.
