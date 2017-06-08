## RaspLab  

Per creare un lavoro di gruppo efficiente e buon organizzato bisogna per prima cosa darsi dei ruoli. Tutti devono saper che compito svolgere in modo da rendere il lavoro più facile e veloce.  
Abbiamo iniziato controllando che tutto il materiale fosse presente nella scatola e non presentasse segni di malfunzionamento. 

Per prima cosa abbiamo installato la .iso di Linux nel Raspberry pi 3 dato in dotazione, e abbiamo fatto la nostra prima esperienza con l'interfaccia grafica e con tutte le varie applicazioni.  
Successivamente usando il terminale linux abbiamo configurato il notebook di un nostro compagno di gruppo perché non eravamo in possesso dell'adattatore necessario per vedere a video il sistema operativo di Raspberry.  
Poi, per interfacciare il raspberry alla matrice, è stato necessario realizzare un prototipo di scheda elettronica. Per realizzarlo abbiamo consultato varie documentazioni. La prima si è rivelata errata, per testarla abbiamo usato una basetta, dei cavi e dei saldatori. Abbiamo saldato direttamente i cavi alla basetta. La prima configurazione non si è rivelata funzionante. Per la seconda abbiamo trovato la documentazione di un progetto analogo. Interpretando correttamente la piedinatura, e saldando dei pin sulla basetta siamo riusciti a mostrare delle figure usando [questa repository](https://github.com/hzeller/rpi-rgb-led-matrix). Successivamente abbiamo visionato i programmi all'interno della repository e ne abbiamo ricavato un ottimo programma di base su cui lavorare. Con il programma abbiamo realizzato un sito in flask in cui si può inserire il testo da visualizzare su una o due righe. Abbiamo poi configurato l'opzione di inserimento della immagini nel sito, che verranno visualizzate sulla basetta. Inoltre stiamo configurando l'opzione di aggiornamento automatico, che visualizzerà la materia e il professore di una classe in una specifica ora.


