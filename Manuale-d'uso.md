## Installare in sistema operativo sul Raspberry  
I passi per installare il sistema operativo sono i seguenti:
1. Scaricare la .iso raspbian da questo [sito](https://www.raspberrypi.org/downloads/raspbian/).
2. Scaricare Win32Disklmager da questo [sito](https://sourceforge.net/projects/win32diskimager/).
3. Usare Win32Disklmager per flashare il sistema operativo sulla scheda SD.
4. Una volta terminato il caricamento, il sistema operativo sarà installato sulla SD e sarà pronta per essere usata.

##  Creazione interfaccia a linea di comando e grafica in remoto
1. Per installare l'interfaccia a remoto usare il comando `$sudo apt-get install tightvncserver`
2. Per far partire il server VNC usiamo il comando `$vncserver :1` 

## Creazione prototipo   
#### Requisiti:
1. Basetta 
2. Cavo PATA (16 pin)
3. Cavo PATA (40 pin)
4. Almeno 14 jumper (femmina-femmina)
5. 2*40 pin (sotto e sopra la basetta)
6. 2*16 pin (sotto e sopra la basetta)
7. Saldatore a stagno 

#### Metodo di creazione:  
1. Inserire le prime 2 serie (da 40 e da 16 pin). 
2. Dall'altra parte della basetta saldare altre 2 serie di pin in modo da avere un collegamento tra le due parti della basetta con i pin (maschio-maschio)
3. Con lo schema del [sito](http://www.tanzilli.com/raspberry_ledpanel) collegare i pin con i jumper seguendo lo schema.
4. Collegare i cavi PATA da 40 e 16 pin rispettivamente dal Raspberry alla matrice 

## Test della matrice 
I passi per testare la matrice sono:
1. Collegare la matrice ad un generatore di tensione a 5V (non maggiore)
2. Collegare il prototipo alla matrice con il cavo PATA
3. Scaricare un programma di esempio dal [sito](https://github.com/hzeller/rpi-rgb-led-matrix/tree/master/examples-api-use) e provarlo dal terminale linux
4. Per eseguire il programma usare il comando `$sudo ./demo -D 0 --led-no-hardware-pulse`
5. Infine verificare sulla matrice venga visualizzato un quadrato, in caso ci fossero degli errori, ripetere l'operazioni

## Creazione sito 
1. Usando come documentazione il [sito](http://flask.pocoo.org/) abbiamo creato il sito da dove pilotiamo la matrice
2. Importare la librerie Flask, render_template, request, flash, redirect e url_for da flask (from flask import Flask, render_template, request, flash, redirect, url_for)

## Come installare il programma su un raspberry
1. Scaricare il file install.sh dal [link](https://github.com/RaspLab/RaspLab)
2. Spostarlo nella home del raspberry e avviarlo con il terminale
3. Usare il comando `$sudo sh install.sh`

## Funzionamento install.sh  
1. Clona il programma da github 
2. Installa le librerie necessarie
3. Fa in modo che il sistema si sposti nella cartella ~/RaspLab/python ad ogni avvio
4. Modifica il file autostart aggiungendo la riga @python3 (percorso del sito)
5. Riavvia il Raspberry

