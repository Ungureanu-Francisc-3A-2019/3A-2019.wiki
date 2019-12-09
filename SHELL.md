1. Linux è un sistema operativo multi-processing (multi-processo, può eseguire più programmi contemporanaemente).

2. Shell scripting: è un contenitore dove ci da un interfaccia testuale al sistema operativo

3. Shell script: È come si programma su Linux. Si codifica sul terminale che è una specie di interprete dei comandi, ci sono due tipi di comandi interni e esterni( se facciamo un programma non è parte dei comandi interni ). Per accedere ai comandi interni basta andare sul terminale e scrivere help.




Andare sul terminale ( tramite ad esso possiamo accedere alla shell ) poi Interprete comandi, interni o esterni

-In(tastiera) -Out(schermo) -Err(schermo) questi 3 flussi possono essere ri-diretti, per esempio in un'altra direzione(un file) al posto dello schermo

per quanto riguardo l'out si fa: comando > filename.txt per invece l'in si fa: comando < filename Quando scriviamo uno script per renderlo un comando dobbiamo. my-script.sh x(usando la x) chmod +x my-script la variabile di sistema è PATH(sempre in maiuscolo) dove va a cercare i comandi 
Esercizio 

utente@utente ~ $ echo 'nome=Francisc' >> script.sh

utente@utente ~ $ cat script.sh

nome=Francisc

utente@utente ~ $ ls

Documenti GlassFish_Server Immagini Modelli Musica NetBeansProjects Ocsinventory-Unix-Agent-2.3 pt Pubblici Scaricati script.sh Scrivania Video

utente@utente ~ $ echo 'nato_a=Torino' >> script.sh

utente@utente ~ $ cat script.sh

nome=Francisc

nato_a=Torino

utente@utente ~ $ echo 'echo "Il mio nome: $nome"' >> script.sh

utente@utente ~ $ cat script.sh

nome=Francisc
nato_a=Torino

echo "Il mio nome: $nome"

utente@utente ~ $ echo 'echo "Sono nato a $nato_a"' >> script.sh

utente@utente ~ $ cat script.sh

nome=Francisc

nato_a=Torino

echo "Il mio nome: $nome"

echo "Sono nato a $nato_a"

utente@utente ~ $

CICLO/LOOP

for nome (in parole);do..(comando/i)...;done

ES

1)for nome in Bianchi Rossi Verdi

do

echo $nome

done

2)for nome in "Mario Bianchi" "Roberto Rossi" "Veronica Verdi"

do

echo $nome

done

I flussi principali sono:

Tastiera = STD In ----->

Schermo = STD Out <-----

Schermo = Err <-----

Ciò che viene generato e visualizzato a schermo(STD out), posso reindirizzarlo in un file, quindi salvarlo in esso

comando > filename.txt

Per reindirizzare ciò che viene scritto da tastiera(STD in)

comando < filename.txt

Per creare un proprio comando, creiamo uno script (my-script.sh), in questo modo questa combinazione di comandi viene considerato un comando assestante.

$PATH è una variabile di sistema