# Troubleshooting — Lab 1 (Linux User & Group Management)

Questo file documenta i principali problemi incontrati durante il laboratorio
e le relative soluzioni adottate, seguendo un approccio metodico.

---

## Problema 1 — Utente non riesce a scrivere nella directory condivisa

**Problema**  

L’utente `mario` riceve errore `Permission denied` quando tenta di creare
un file nella directory `/srv/shared`.

**Diagnosi**

- La directory `/srv/shared` esiste
- L’utente `mario` appartiene al gruppo `shared`
- I permessi della directory non includono setgid e scrittura per il gruppo

Verifica effettuata con:

```bash
ls -ld /srv/shared
```

Soluzione:

```bash
sudo chown root:shared /srv/shared
sudo chmod 2770 /srv/shared
```

Dopo aver corretto i permessi e rinnovato la sessione utente,
l’accesso è stato ripristinato.

Risultato:
L’utente mario può ora creare file nella directory condivisa.


### Problema 2 — Utente aggiunto a un gruppo ma senza accesso immediato

**Problema**
Dopo l’aggiunta dell’utente mario al gruppo shared, l’accesso alla directory
continua a fallire.

**Diagnosi**

- L’utente è correttamente presente nel gruppo (groups mario)
- La sessione utente non è stata ricaricata

Soluzione:

```bash
newgrp shared
```

oppure logout/login dell’utente.

Risultato:
I nuovi gruppi vengono applicati correttamente e l’accesso funziona.

### Problema 3 — Utenti creati senza password

**Problema**
Gli utenti anna e guest1 non riescono a effettuare login.

**Diagnosi**

- Account creati correttamente
- Password non impostata

Verifica con:

```bash
sudo passwd -S anna
sudo passwd -S guest1
```

Soluzione:

```bash
sudo passwd anna
sudo passwd guest1
```

Risultato:
Gli utenti possono ora effettuare login correttamente.
