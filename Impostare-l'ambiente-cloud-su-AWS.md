Definiamo in questa pagina la procedura per ricreare le funzioni AWS utilizzate per il progetto.
La procedura è implementata in step numerati.  
La guida fa riferimento all'utilizzo di AWS in lingua italiana. 
  
[Link](https://aws.amazon.com/it/) AWS.  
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
5. Proseguire ora con la creazione di un endpoint

# AWS API Gateway
1.  Digitare `API Gateway` nella barra di ricerca in alto a sinistra.
1.  Entrare nella console di AWS API Gateway, cliccare su `Crea API`. 
1.  Scegliere `API REST` e cliccare `Crea`. 
1.  Su `Dettagli API` scegliere `Nuova API`. 
1.  Scegliere un nome per l'API. (ex: `MyApi`)
1.  Lasciare il tipo di endpoint in `Regionale` e cliccare su `Crea API`.  
1.  Dopo aver creato l'api procediamo a creare una risorsa, cliccare quindi `Crea risorsa`. 
1.  Per la creazione della risorsa lasciamo sia `Risorsa proxy` sia `CORS` in off e scegliamo un nome per la risorsa. (ex: `myResource`)  
1.  Cliccare su `Crea risorsa`. 
1.  Dopo aver creato la risorsa dobbiamo creare un metodo, cliccare quindi su `Crea metodo`. 
1.  In `Tipo di metodo` selezionare `ANY`
1.  Scegliere `Funzione Lambda`. 
1.  Selezionare `Integrazione proxy lambda`. 
1.  Su `Funzione Lambda` scegliere la funzione creata in precedenza. 
1. Lasciare il resto nelle impostazioni di default e cliccare `Crea metodo`. 
1. Creato il metodo procedere cliccando `Implementa API`. 
1. In `Fase` selezionare `Nuova fase`, scegliere un nome per la fase e cliccare `Distribuire`. 
Dopo aver implementato l'api possiamo vedere l'url dell'endpoint in `Dettaglio fase` --> `Richiama URL`

