# Global variabler
  fName: er formfeltet fornavn valideret <br>
  eName: er formfeltet efternavn valideret 

## Realtime validering

### Event listener 
    hold øje med tastetryk på en specifik domElement (eventlistener)
    send event til realtimeValidator

### RealtimeValidator
    kræver: grænseværdi, antal karakterer i dom element
    sammenlign grænseværdi med antal karakterer 
    hvis over grænseværdi farv border på dom elementet(tekstfelterne) grøn og sæt fName eller eName til true. 
    hvis ikke, så farv border rød og sæt fName eller eName til false.  

### submit validation 

        **KRAV: **
        Fornavn – min. 2 karakterer
	Efternavn – min. 2 karakterer 
        E-mail – Skal valideres som valid e-mail ”@”
        formen forsvinder og en alert der meddeler gennemførelsen med teksten "Tak for dine oplysninger" 
        
   
