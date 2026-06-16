# Esercizio
Crea un oggetto che rappresenti un corso con un oggetto innestato per il docente. Mostra a console il nome del docente.

## Descrizione
- nome studente
- cognome studente
- età studente
- nome del corso
- nome docente
- cognome docente

## Codifica
``` js
const studente = {
    nome: "Veronica",
    cognome: "Langella",
    eta: 26,
    corso: "Ai Web Development",
    docente: {
        nome: "Mario",
        cognome: "Rossi"

    }
};

console.log(studente.docente.nome);
```

