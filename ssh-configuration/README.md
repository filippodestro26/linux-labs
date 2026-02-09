# Lab 2 — SSH Configuration & Security (Linux)

## Obiettivo
Configurare e mettere in sicurezza il servizio SSH su un sistema Linux reale
(Ubuntu Server in macchina virtuale), simulando attività tipiche di un
IT Support / Sistemista Junior.

Il laboratorio è focalizzato su:
- accesso remoto sicuro
- hardening di base
- troubleshooting reale

---

## Ambiente
- Sistema operativo: Ubuntu Server 24.04 LTS
- Ambiente: macchina virtuale
- Utenti locali con privilegi sudo

---

## Attività svolte
- Verifica e installazione del servizio OpenSSH
- Avvio e abilitazione del servizio SSH all’avvio del sistema
- Test di accesso SSH con utente non root
- Analisi della configurazione SSH
- Disabilitazione del login root via SSH
- Analisi dei file di configurazione inclusi (`sshd_config.d`)
- Blocco dell’account root (best practice di sicurezza)
- Verifica del comportamento tramite test reali

---

## Risultato
- Accesso SSH consentito esclusivamente a utenti autorizzati
- Login root via SSH disabilitato
- Account root bloccato
- Configurazione SSH sicura e funzionante
- Problemi reali identificati e risolti con metodo
