Welcome to the AGV_esp_simulation wiki!

L'obiettivo del progetto consiste nel gestire una macchina a stati attraverso l'impiego di un microcontrollore e servizi cloud.   
Per questo progetto abbiamo deciso di simulare la macchina a stati di un AGV (Automated Guide Vehicle) utilizzando una funzione lambda per gestire gli stati e le transizioni. In particolare abbiamo collegato ad un microcontrollore esp32 dei Led per indicare lo stato dell'AGV e delle periferiche di input per le transizioni.  
  
Per poter replicare il progetto seguire le pagine della wiki per la [realizzazione del circuito](https://github.com/MarshallDz/AGV_esp_simulation/wiki/Realizzazione-circuito) e la [guida sulla parte cloud](https://github.com/MarshallDz/AGV_esp_simulation/wiki/Impostare-l'ambiente-cloud-su-AWS)   
## Descrizione della macchina a stati 
Abbiamo collegato alla scheda esp32 due pulsanti ed un potenziometro. Utilizziamo il primo pulsante per comunicare un evento 'azione', con cui si intende che l'AGV viene richiamato per eseguire delle operazioni che fanno parte del suo processo di lavoro. 

![image](https://github.com/user-attachments/assets/8f5febbc-96dd-4110-bb03-7c1989e7012d)  
  
![image](https://github.com/user-attachments/assets/f3fbb011-aa61-4fd5-8ff7-006c5820447b)


