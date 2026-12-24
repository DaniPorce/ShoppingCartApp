# ShoppingCartApp

Piccola applicazione console C#/.NET 8 per aggiungere articoli a un carrello, mostrarli e calcolarne il totale. Il carrello vive solo in memoria e si svuota quando il programma termina.

## Requisiti e avvio

Installa .NET SDK 8, poi dalla cartella del repository:

```bash
dotnet run
```

## Tutorial

Nel menu scegli:

1. **Aggiungi un articolo**: inserisci un nome non vuoto e un prezzo numerico maggiore o uguale a zero (ad esempio `Pane`, `2.50`). Se il prezzo non viene riconosciuto, controlla il separatore decimale richiesto dalle impostazioni locali del sistema.
2. **Visualizza articoli**: mostra nome e prezzo di ogni elemento aggiunto.
3. **Calcola totale**: somma i prezzi degli articoli.
4. **Esci**: chiude il programma.

Puoi aggiungere più articoli prima di visualizzare o calcolare il totale. Non sono previste quantità, sconti, rimozione di articoli o salvataggio su file/database.

## Verifica

```bash
dotnet build
dotnet test
```
Il progetto al momento contiene un'applicazione console, ma non una suite di test dedicata.
