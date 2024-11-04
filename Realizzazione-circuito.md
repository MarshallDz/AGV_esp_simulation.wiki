Welcome to the AGV_esp_simulation wiki!
# Descrizione circuito e collegamenti
Componenti del circuito:
* Microcontrollore Esp32 wroom kit
* Breadboard
* Led
* Potenziometro 10kΩ 
* Pulsanti tipo push 4 terminali
* Resistenze  
  
***

Per realizzare il circuito, posizioniamo nel circuito i 4 led, il catodo di ogni led deve essere collegato ad una resistenza di 220 Ω che poi andrà a GND, l'anodo lo colleghiamo alle porte input dell'esp32. Per scegliere i pin di ingresso ci affidiamo al pinout del microcontrollore, nel nostro caso colleghiamo i led rispettivamente ai pin 17, 5, 18, 19. I pulsanti devono essere collegati alla Vin, a GND attraverso una resistenza da 10 kΩ e un terzo piede viene collegato ad un pin dell'esp32. Colleghiamo i pulsanti ai pin 4 e 16. Il potenziometro ha tre terminali: Vin, GND e OUT. Essendo il potenziometro un input analogico, colleghiamo il terminale OUT (quello mediano) ad un pinout ADC, scegliamo il 34. Infine, colleghiamo alla linea di alimentazione negativa il pin GND dell'esp32 e a quella positiva il pin dei 3.3v.  
## Software
Per la realizzazione del programma utilizziamo l'IDE Arduino. Il codice da utilizzare può essere copiato dalla repository di Github all'interno del file [AGV_controller.ino](https://github.com/MarshallDz/AGV_esp_simulation/blob/main/AGV_controller.ino).  
Per utilizzare il programma bisogna prima andare ad installare i package necessari. Innanzitutto, andando su File->Preferenze->URL aggiuntive aggiungiamo il seguente link: https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json (basta copiarlo ed incollarlo) e poi premere ok.
![immagine](https://github.com/user-attachments/assets/5e785b63-c82d-4169-a0c9-dfd11ef9b5ab)  
Poi dal gestore librerie aggiungiamo la libreria ArduinoJson da Benoit Blanchon.  
  
![immagine](https://github.com/user-attachments/assets/29af08e1-7ae9-45dd-b996-c23aa8d89222)

## Installazione driver 
Per poter caricare il nostro codice nel microcontrollore potrebbe essere necessario scaricare il driver CP210x per la porta COM. Andiamo quindi nel seguente [link](https://www.silabs.com/developer-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)
![image](https://github.com/user-attachments/assets/277f8065-0bed-4dc5-87ea-b15b5f80c879)


Procediamo scaricando il file .zip in base al sistema operativo. Quando il download sarà terminato sarà necessario estrarre i file ed eseguire l'eseguibile, come da foto. 

Esempio installazione Windows.  
![Ide_installer](https://github.com/user-attachments/assets/70a1f837-ceaa-40c5-ae54-7354ca559a1c)

### Design del circuito
![Screenshot 2024-10-10 at 20-01-59 Circuit Design App for Makers- circuito io](https://github.com/user-attachments/assets/ea3fd435-23ee-45e7-9d42-1200cbc30260)

### Pinout esp32 
![ESP32-Pinout](https://github.com/user-attachments/assets/bbefd015-64c7-40bd-b74e-d9f07a9a162f)

