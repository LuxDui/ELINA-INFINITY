# ELINA INFINITY™ — Guida di avvio / Getting started

[Italiano](#italiano) · [English](#english) · [Download IT](https://elinainfinity.com/it/download/) · [Download EN](https://elinainfinity.com/en/download/) · [Sito ufficiale / Official website](https://elinainfinity.com/) · [SHA-256](SHA256SUMS)

## Italiano

ELINA INFINITY è un progetto di Duilio Ermanno Mancino per usare un assistente IA sul proprio computer. Qui trovi la guida per le tre versioni di prova gratuite: Portable e Build 10 del 24 dicembre 2026, Build 11 Beta del 29 dicembre 2026. **Questo repository contiene solo documentazione e impronte**, non le immagini né il codice sorgente. Scarica le immagini solo dalla [pagina Download ufficiale](https://elinainfinity.com/it/download/). Scegli la versione, compila il modulo e conferma l’indirizzo con il codice ricevuto via email. Il link di download scade dopo 24 ore.

| Versione | File da verificare | Dimensione | Uso |
| --- | --- | --- | --- |
| ELINA OS Alpha 1 Build 10 | `ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso` | 9.18 GiB | Installazione su disco, UEFI |
| ELINA OS Build 11 Beta | `ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso` | 9.19 GiB | Installazione su disco, UEFI o BIOS tradizionale |
| ELINA Portable R10RC1 | `ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz` | 8.48 GiB | Avvio da chiavetta USB |

Vuoi provare ELINA senza installarla sul PC? Scegli **Portable**. Se vuoi installare il sistema su un disco dedicato, scegli **ISO**. Le tre immagini sono per PC x86-64 (AMD64). Puoi preparare la chiavetta su un Mac, ma questo non implica che il Mac sia compatibile con ELINA. I test documentati per queste versioni sono su macchine virtuali; le prove su PC fisici riguardano versioni precedenti.

**Build 11 Beta:** la [Libreria](https://elinainfinity.com/it/library/) parte vuota. Puoi aggiungere documenti TXT, EPUB e PDF. Neural Grid 0.5.2 è sperimentale: l’abbinamento è disattivato all’installazione. Usalo solo su una rete domestica di fiducia. L’abbinamento è stato provato tra tre macchine virtuali, non su PC fisici. Nella Build 10 l’abbinamento resta disattivato.

[Modifiche della Build 11](https://elinainfinity.com/it/changelog/#os11) · [Limiti e verifiche aperte](https://elinainfinity.com/it/download/#gate) · [Licenze](https://elinainfinity.com/it/legal/#licences)

### Controlla il file prima di scrivere la chiavetta

Apri il terminale nella cartella del file. Esegui **solo la riga della versione che hai scaricato**. Per Portable verifica il file `.img.xz` prima di estrarlo.

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

**macOS · Terminal**

```sh
shasum -a 256 'ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
shasum -a 256 'ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
shasum -a 256 'ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

**Linux**

```sh
sha256sum 'ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
sha256sum 'ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
sha256sum 'ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

Confronta tutte le 64 cifre esadecimali con la riga del file corrispondente. Maiuscole e minuscole sono equivalenti. **Se non coincidono, fermati: non avviare e non installare l’immagine.**

```text
8b066e43f9fd11ec4b12d2698d6c1c1a696e377a944d227a47fcef8781bcaf02  ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso
2fdbd7fc7dc8d0725dfdc501dafe6b1f15c1343e3366b4e98b5e9e60db746b63  ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso
61cbcdbe6aa88c10214fbd43c57cbf2229d5a24fc86fc5b1e4ffe4871e629f5a  ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz
```

### Prepara la chiavetta

1. Salva i dati e scollega i dischi esterni non necessari. **La scrittura cancella tutto sulla chiavetta selezionata.** Usa una chiavetta vuota. Per Portable deve contenere l’immagine estratta da 16 GiB, non solo il file compresso.
2. Apri [balenaEtcher](https://etcher.balena.io/). Seleziona **Flash from file** e scegli la ISO oppure l’immagine Portable. Se il programma non apre il file `.img.xz`, estrailo con uno strumento compatibile con XZ e seleziona il file `.img`. Non copiare il file sulla chiavetta come un normale documento.
3. Con **Select target** scegli la chiavetta. Controlla modello e capacità, poi scegli **Flash**. Attendi la fine della verifica prima di estrarla. Se il sistema propone di formattarla, annulla.
4. Collega la chiavetta al PC di destinazione. All’avvio apri il menu di boot del produttore e scegli la voce **UEFI** della chiavetta. La sola Build 11 Beta supporta anche il BIOS tradizionale. Se la voce non appare, consulta il manuale del PC.

### Avvia o installa

- **Portable:** avvia dalla chiavetta e lasciala collegata mentre usi ELINA. Non avviare un’installazione sul disco interno. Spegni il sistema prima di rimuoverla.
- **ISO:** la chiavetta avvia l’installatore. **L’installazione cancella l’intero disco di destinazione**, incluse le partizioni e il sistema precedente. Esegui un backup, scollega i dischi che vuoi preservare e controlla modello e capacità del disco di destinazione. Se non sei sicuro, annulla. Al termine segui le istruzioni dell’installatore per rimuovere la chiavetta e riavviare dal disco.

## English

ELINA INFINITY is a project by Duilio Ermanno Mancino to run an AI assistant on your own computer. This guide covers three free test builds: Portable and Build 10 dated 24 December 2026, and Build 11 Beta dated 29 December 2026. **This repository contains documentation and checksums only**, not installation images or source code. Get the images only from the [official download page](https://elinainfinity.com/en/download/). Choose a build, fill in its form and confirm your email address with the code you receive. The download link expires after 24 hours.

| Build | File to verify | Size | Purpose |
| --- | --- | --- | --- |
| ELINA OS Alpha 1 Build 10 | `ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso` | 9.18 GiB | UEFI installation on disk |
| ELINA OS Build 11 Beta | `ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso` | 9.19 GiB | Disk installation, UEFI or legacy BIOS |
| ELINA Portable R10RC1 | `ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz` | 8.48 GiB | Boot from a USB drive |

To try ELINA without installing it on your PC, choose **Portable**. To install the system on a dedicated disk, choose the **ISO**. All three images target x86-64 (AMD64) PCs. You can prepare a USB drive on a Mac, but this does not imply ELINA will run on that Mac. The documented tests for these builds used virtual machines. Physical PC tests covered earlier builds.

**Build 11 Beta:** the [Library](https://elinainfinity.com/en/library/) starts empty. You can add TXT, EPUB and PDF files. Neural Grid 0.5.2 is experimental: pairing is off by default. Use it only on a trusted home network. Pairing was tested between three virtual machines, not physical PCs. Pairing remains disabled in Build 10.

[Build 11 changes](https://elinainfinity.com/en/changelog/#os11) · [Limitations and open questions](https://elinainfinity.com/en/download/#gate) · [Licences](https://elinainfinity.com/en/legal/#licences)

### Verify the file before writing the USB drive

Open a terminal in the folder containing the file. Run **only the line for the build you downloaded**. Check the Portable `.img.xz` file before extracting it.

**Windows · PowerShell**

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

**macOS · Terminal**

```sh
shasum -a 256 'ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
shasum -a 256 'ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
shasum -a 256 'ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

**Linux**

```sh
sha256sum 'ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso'
sha256sum 'ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso'
sha256sum 'ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz'
```

Compare all 64 hexadecimal digits with the matching filename below. Letter case does not matter. **If they differ, stop. Do not boot or install the image.**

```text
8b066e43f9fd11ec4b12d2698d6c1c1a696e377a944d227a47fcef8781bcaf02  ELINA-INFINITY-OS-ALPHA1-BUILD10-INSTALL-amd64.iso
2fdbd7fc7dc8d0725dfdc501dafe6b1f15c1343e3366b4e98b5e9e60db746b63  ELINA-INFINITY-OS-BUILD11-PUBLIC-BETA-INSTALL-amd64.iso
61cbcdbe6aa88c10214fbd43c57cbf2229d5a24fc86fc5b1e4ffe4871e629f5a  ELINA-INFINITY-PORTABLE-R10RC1-amd64.img.xz
```

### Prepare the USB drive

1. Back up your data and unplug unnecessary external drives. **Writing the image erases the selected USB drive.** Use an empty drive. For Portable, it must fit the 16 GiB extracted image, not just the compressed file.
2. Open [balenaEtcher](https://etcher.balena.io/). Choose **Flash from file** and select the ISO or Portable image. If the app does not open the `.img.xz` file, extract it with an XZ-compatible tool and select the resulting `.img`. Do not simply copy the file to the USB drive.
3. Choose **Select target** and check the USB drive model and capacity before selecting **Flash**. Wait for validation to finish. If prompted to format the drive, cancel.
4. Connect the drive to the target PC. Open the manufacturer's boot menu at startup and choose the **UEFI** entry for the USB drive. Only Build 11 Beta also supports legacy BIOS. If the entry does not appear, consult the PC manual.

### Boot or install

- **Portable:** boot from the USB drive and leave it connected while using ELINA. Do not start an installation on the internal disk. Shut down before removing the drive.
- **ISO:** the USB drive starts the installer. **Installation erases the entire target disk**, including partitions and the previous operating system. Back up your data, disconnect drives you want to preserve and check the target disk model and capacity. Cancel if in doubt. When installation finishes, follow the installer instructions to remove the USB drive and restart from the disk.

[USB writing reference](https://ubuntu.com/desktop/docs/en/latest/how-to/create-a-bootable-usb-stick/) · [PowerShell Get-FileHash](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/get-filehash)
