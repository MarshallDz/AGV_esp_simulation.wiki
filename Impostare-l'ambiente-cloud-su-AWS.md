Definiamo in questa pagina la procedura per ricreare le funzioni AWS utilizzate per il progetto.
La procedura è implementata in step numerati.  
La guida fa riferimento all'utilizzo di AWS in lingua italiana. 
  
[Link](https://aws.amazon.com/it/) AWS.  
# AWS API Gateway
Creiamo per prima cosa l'endpoint che utilizzeremo per comunicare con la funzione lambda.  
1. Accedere alla console AWS accedendo con il proprio account root.
2. Digitare `API Gateway` nella barra di ricerca in alto a sinistra.
3. Entrati nella console di AWS Lambda, cliccare su `Crea API`. 
4. Scegliere `API REST` e cliccare `Crea`

# AWS Lambda
1. Accedere alla console AWS accedendo con il proprio account root;
2. Digitare `Lambda` nella barra di ricerca in alto a sinistra
3. Entrati nella console di AWS Lambda, cliccare su `Crea funzione`  
    3.1 Selezionare _Autore da zero_   
    3.2 Scegliere un nome per la funzione lambda. (ex: `MyLambda`)  
    3.3 Su runtime scegliere `python 3.12`
    3.4 Lasciamo il resto delle opzione nei loro valori de default  
    3.5 Clicchiamo `Crea funzione`
4. Dopo aver creato la funzione, nella sezione `Codice` incolliamo il codice contenuto in [lambda_function.py](https://github.com/MarshallDz/AGV_esp_simulation/blob/main/lamba_function.py) della repository di Github