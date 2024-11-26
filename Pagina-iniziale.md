Welcome to the AGV_esp_simulation wiki!

L'obiettivo del progetto consiste nel gestire una macchina a stati attraverso l'impiego di un microcontrollore e servizi cloud.   
Per questo progetto abbiamo deciso di simulare la macchina a stati di un AGV (Automated Guide Vehicle) utilizzando una funzione lambda per gestire gli stati e le transizioni. In particolare abbiamo collegato ad un microcontrollore esp32 dei Led per indicare lo stato dell'AGV e delle periferiche di input per le transizioni.  
  
Per poter replicare il progetto seguire le pagine della wiki per la [realizzazione del circuito](https://github.com/MarshallDz/AGV_esp_simulation/wiki/Realizzazione-circuito) e la [guida sulla parte cloud](https://github.com/MarshallDz/AGV_esp_simulation/wiki/Impostare-l'ambiente-cloud-su-AWS)   
## Descrizione della macchina a stati 
Abbiamo collegato alla scheda esp32 due pulsanti ed un potenziometro. Utilizziamo il primo pulsante per comunicare un evento 'azione', con cui si intende che l'AGV viene richiamato per eseguire delle operazioni che fanno parte del suo processo di lavoro. L'AGV si trova inizialmente nella sua stazione, quando riceve un primo input 'azione' l'AGV si mette in moto per dirigersi verso la stazione di carico. Al secondo input 'azione' l'AGV è arrivato nella stazione di carico e attende di essere caricato. In questo caso l'AGV si attende un input di carico che forniamo utilizzando il potenziometro. Dopo aver girato il potenziometro l'AGV si avvia verso la stazione di scarico. Quando il potenziometro viene messo a zero, quindi girato verso il piede collegato a GND, l'AGV si è scaricato e ritorna in stazione. Termina così la sequenza dell'AGV. L'AGV in qualsiasi stato esso si trovi, può ricevere un evento per andare nello stato 'emergenza'. Da tale stato l'AGV esce solo se riceve come input un evento 'azione'. 

## Comunicazione con i servizi cloud
Nel nostro progetto, il circuito collegato all'esp32 rappresenta quindi una sorta di controller per la macchina a stati. Infatti con i Led andiamo a segnalare lo stato corrente dell'AGV, mentre con i pulsanti ed il potenziometro andiamo a registrare degli eventi che causano la transizione degli stati. L'esp32 comunica con un endpoint creato con AWS API Gateway, attraverso richieste http l'esp32 può ricevere lo stato corrente della macchina a stati oppure inviare un evento alla funzione che gestisce la macchina a stati. L'api funge da trigger per la funzione lambda che riceve i dati attraverso parametri nella stringa di URL. La funzione in base al parametro input `input_event` riesce a calcolare il nuovo stato dell'AGV. La `response` della funzione lambda viene restituita all'esp32. Il nuovo stato verra segnalato visivamente. In AWS salviamo in un oggetto creato dentro un bucket S3 tutti i log. Ovvero abbiamo un file json che salva i log strutturati come: timestamp, stato attuale, evento, nuovo stato, messaggio. In questo modo abbiamo una storia di tutto quello che è successo e di tutti gli eventi e transizioni. Oltretutto essendo che l'ultimo stato è salvato in AWS, ad ogni accensione dell'AGV sappiamo qual'era il suo ultimo stato e la funzione Lambda può prelevare questa informazione direttamente da S3. Se ad esempio ci dovesse essere un problema con l'AGV, e questo per caso si spegnesse, non dovrà ripartire dallo stato iniziale 'in stazione', ma una volta riaccesso sappiamo in quale stato era e farlo ripartire direttamente da li. Nella seguente tabella riassumiamo il significato del comportamento di ogni dispositivo del circuito:  
|Periferica | Comportamento | Significato |
|----|---------|----------------|
|Led1|Acceso fisso | L'agv si trova in stazione|
|Led1|Lampeggiante| L'agv è in movimento verso carico|
|Led2|Lampeggiante| L'agv è in attesa del carico|
|Led2|Acceso fisso| L'agv è in attesa di andare allo scarico|
|Led3|Lampeggiante| L'agv attende di essere scaricato|
|Led4|Acceso fisso| L'agv è in stato di emergenza|

|Periferica | Evento |Significato |
|----|---------|----------------|
|Pulsante1|azione|L'agv viene chiamato|
|Pulsante2|Emergenza|L'agv entra in stato di emergenza|
|Potenziometro|carico o scarico|L'agv viene caricato o scaricato in base al valore della resistenza del potenziometro|




![immagine](https://github.com/user-attachments/assets/8f756011-54b3-4a6a-b30d-5d9d1573c48c)  

![immagine](https://github.com/user-attachments/assets/fc358923-c254-47cc-a607-abd313301c83)

## Limiti del progetto
- Il fatto che l'AGV una volta scaricato passi immediatamente allo stato 'in stazione' è dovuto ad una limitata quantità di input dell'Esp32 scelta per questo progetto. Infatti avremmo potuto creare una macchina a stati più efficiente permettendo all'AGV di andare allo stato 'navigazione', in modo che da li si potrebbe scegliere di rimandarlo alla stazione di carico oppure in stazione.   

- L'interesse principale del progetto consiste nella comunicazione a servizi cloud di alcuni parametri di sensori collegati ad un microcontrollore. Il progetto necessita pertanto di una connessione wifi. Abbiamo preso in considerazione di espandere il progetto in modo da prevedere un controllo della macchina a stati offline senza AWS. L'idea iniziale era quella di duplicare la logica della gestione della macchina a stati presente nella funzione Lambda all'interno del microcontrollore, cosicché nel caso non fosse stato possibile collegarsi alla rete, la macchina a stati sarebbe potuta essere direttamente controllata in locale. Inoltre anche i logs degli eventi sarebbero stati salvati in locale. Poi, una volta ristabilita la connessione, si sarebbe aggiornato il bucket S3 e ripreso il normale funzionamento con la logica gestita dalla Lambda. Il problema con tutto ciò nasce dal fatto che l'esp32 non ha molta memoria per poter salvare tutti i logs, inoltre anche la comunicazione con il computer risulta complicata, in quanto sarebbe stato necessario avere un ulteriore programma che legge i dati dalla porta seriale, salva i logs, e poi in qualche modo spedirli al bucket S3 per aggiornalo. Il problema sarebbe anche facilmente risolvibile, ma risulterebbe piuttosto insensato. 

