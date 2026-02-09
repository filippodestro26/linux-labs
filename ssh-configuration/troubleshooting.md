# Troubleshooting — Lab 2 (SSH Configuration & Security)

Questo documento descrive i problemi reali incontrati durante il laboratorio
di configurazione SSH e le soluzioni adottate seguendo un approccio metodico.

---

## Problema 1 — Il servizio SSH non risulta attivo

**Problema**  
Alla verifica iniziale, il servizio SSH risultava `inactive`.

**Diagnosi**
- Il pacchetto OpenSSH Server non era installato
- Il servizio non era avviato né abilitato

Verifica effettuata con:

```bash
sudo systemctl status ssh
```
**Soluzione**

```bash

sudo apt install openssh-server
sudo systemctl start ssh
sudo systemctl enable ssh
```
**Risultato**
Il servizio SSH è ora attivo e avviato automaticamente al boot.


## Problema 2 — Login root via SSH ancora consentito

**Problema**
Nonostante l’impostazione PermitRootLogin no, il comando
ssh root@localhost continuava a richiedere la password.

**Diagnosi**

- Il file `/etc/ssh/sshd_config` era configurato correttamente
- Ubuntu utilizza file di configurazione aggiuntivi in `sshd_config.d`
- L’account root disponeva di una password attiva

Verifiche effettuate:

```bash
ls -l /etc/ssh/sshd_config.d/
sudo passwd -S root
```

**Soluzione**

- Analisi del file `50-cloud-init.conf`
- Blocco definitivo dell’account root

```bash
sudo passwd -l root
```

**Risultato**

- Account root bloccato (`root L`)
- Accesso SSH root impossibile
- Accesso consentito solo tramite utenti con privilegi sudo

## Considerazioni finali

Questo laboratorio ha evidenziato come, in ambienti reali,
la sicurezza SSH richieda l’analisi completa del sistema,
inclusi file di configurazione aggiuntivi e stato degli account.