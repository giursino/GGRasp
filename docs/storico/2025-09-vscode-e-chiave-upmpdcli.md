# 08/09/2025 - VS Code Remote-SSH non supportato, chiave repository upmpdcli

## VS Code Remote-SSH

VS Code non permette piu' di collegarsi tramite SSH e Remote Development: ho tentato di aggiornare
il sistema operativo e la LIBC.

```
15:55:10.719] > [2025-09-08 15:55:10] error This machine does not meet Visual Studio Code Server's prerequisites, expected either...
>
> * find GLIBCXX >= v3.4.26 (but found v3.4.25 instead) for GNU environments
> * find /lib/ld-musl-x86_64.so.1, which is required to run the Visual Studio Code Server in musl environments
```

Il comando `strings /usr/lib/arm-linux-gnueabihf/libstdc++.so.6 | grep GLIBCXX` in effetti non elenca la `GLIBCXX 3.4.26`.

Ho provato ad aggiornare la `libstdc++` ma non ci sono aggiornamenti disponibili:

```
sudo apt-get install --only-upgrade libstdc++6
Lettura elenco dei pacchetti... Fatto
Generazione albero delle dipendenze
Lettura informazioni sullo stato... Fatto
libstdc++6 è già alla versione più recente (8.3.0-6+rpi1).
```

**Esito:** su buster la `libstdc++` resta alla 8.3: VS Code Remote-SSH (e Remote-Tunnels, che
installa lo stesso server) non e' piu' utilizzabile sulla GGRasp. Si risolve solo con il passaggio
a un sistema piu' recente (migrazione a 64 bit).

**Soluzione adottata (12/2026):** l'estensione **SSH FS** (`Kelvin.vscode-sshfs`), che lavora via
SFTP e non installa nulla sulla GGRasp. Errore identico verificato con VS Code 1.145 il 26/12/2026.
Configurazione in [manutenzione.md](../manutenzione.md#modificare-i-file-da-vs-code-ssh-fs).

Nota: VS Code Remote-SSH inoltrava l'agente SSH del PC, ed e' cosi' che i push su GitHub dalla
GGRasp funzionavano senza chiave registrata; ora la chiave della GGRasp e' registrata su GitHub.

## Chiave del repository upmpdcli

Il repository di upmpdcli ha cambiato chiave di firma. Seguita la guida:
https://www.lesbonscomptes.com/pages/signatures.html#APT-IMPORT

```
cd /usr/share/keyrings
sudo mv lesbonscomptes.gpg lesbonscomptes.gpg.SAVE
sudo wget https://www.lesbonscomptes.com/pages/lesbonscomptes.gpg
sudo apt update
```

Il passo di installazione di upmpdcli nel README e' stato aggiornato di conseguenza.
