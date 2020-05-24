Il programma da noi creato utilizzando javascript e HTML simula una partita a memory.

Per iniziare si crea lo spazio in cui successivamente si posizionano le "carte", dopo di che si crea con array in cui dentro si trovano le carte da noi scelte che vorremmo utilizzare per giocare a memory.
Dopo aver fatto ciò si crea una funzione che noi chiamiamo "memory" che ridimensiona e distribuisce ccon un ciclo FOR cosi che ogni immagine abbia le stesse dimensioni. Infine ogni carta è "definita" da un numero con cui possiamo identificare la propria posizione.

Come ultima cosa si verifica se il gioco funziona ovvero si cliccano due carte se sono uguali spariscono dal tavolo da gioco e vengono sostituite con un immagine vuota se no vengono ricoperte. 

# Definizioni Dei Codici

console.log("messaggio") = Scrive nella console il messaggio specificato, a cui si possono aggiungere variabile per vederne il valore
elemento.removeEventListener = Rimuove un evento specificato precedentemente aggiunto
elemento.setAttribute = Imposta il valore di un attributo sull'elemento specificato
elemento.addEventListener = Imposta una funzione che verrà chiamata ogni volta che l'evento specificato verrà eseguito
document.querySelector("#element") = Seleziona tutto il documento all'interno dell'elemento specificato
elemento.push = Aggiunge uno o più elementi alla fine di un array
