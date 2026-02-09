# Lab 2 — SSH Configuration & Security
## Comandi eseguiti

Questo file raccoglie i principali comandi eseguiti durante il laboratorio
di configurazione e messa in sicurezza del servizio SSH.

---

## Verifica e installazione del servizio SSH

```bash
sudo systemctl status ssh
sudo apt update
sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```

### Verifica porta SSH in ascolto

```bash
sudo ss -tlnp | grep ssh
```

### Test accesso SSH locale

```bash
ssh mario@localhost
exit
```

### Analisi configurazione SSH

```bash
sudo nano /etc/ssh/sshd_config
```

Impostazione applicata:

PermitRootLogin no


### Analisi file di configurazione inclusi

```bash
ls -l /etc/ssh/sshd_config.d/
sudo nano /etc/ssh/sshd_config.d/50-cloud-init.conf
```

### Verifica configurazione e riavvio servizio

```bash
sudo sshd -t
sudo systemctl restart ssh
```

### Hardening — Blocco account root

```bash
sudo passwd -l root
sudo passwd -S root
```

### Test finali

```bash
ssh root@localhost
ssh mario@localhost
```