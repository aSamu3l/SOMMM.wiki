# ![](https://avatars0.githubusercontent.com/u/11621357?s=200&v=4) PlatformIO IDE ![](https://avatars0.githubusercontent.com/u/11621357?s=200&v=4)

1. Installare VSCode (consiglio vivamente di usare Linux)
2. Installare una versione abbastanza recente di Python (3.6 o più recente)
3. Installare l'estensione [PlatformIO x VSCode](https://platformio.org/install/ide?install=vscode)
4. Clona la Repository da GitHub `git clone https://github.com/aSamu3l/SOMMM.git`
5. Apri il progetto `SOMMM` tramite PlatformIO

![open project](https://github.com/user-attachments/assets/f5672fb1-3c1d-4239-a89a-42b053272af9)
***
### Per importare le librerie di Python per far funzionare  il progetto:

Apri un nuovo terminale --> `PlatformIO: New Terminal` --> Esegui `pip install pip install css_html_js_minify`

![open terminal](https://github.com/user-attachments/assets/1820d5b5-527e-4919-a7ef-a6dcb9b320fb)
***
### Per importare le dipendenze C/C++ per far funzionare  il progetto:

Apri un nuovo terminale --> `PlatformIO: New Terminal` --> Installa le dipendenze con `pio lib install "packet@^version"`. ES: `pio lib install "GxEPD2@^1.2.10"`