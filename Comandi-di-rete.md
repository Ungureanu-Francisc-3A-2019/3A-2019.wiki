**IP** = Internet Protocol ( indirizzo del proprio computer )

**Ping** = è il segnale che manda la macchina ["ping" + "indirizzo IP" = fa vedere in quanti ms ( millesimi di secondo ) manda il segnale]
Comandi:
1. **ifconfig**: permette di vedere l'indirizzo IP della propria 
2. **nc** = netcat
3. nc -l -p+ "password" comando che serve per creare un server dove si può accedere ad esso da un altro computer semplicemente facendo il comando nc + "indirizzo IP" + "password" ( il server in questione è una semplice chat)
4. **figlet** : è un comando che permette di mandare un messaggio con dei caratteri più "belli" da vedere, prima di poterlo utilizzare bisogna prima installarlo utilizzando il comando [ "sudo" + "apt" + "install" + "figlet" ] dopo averlo installato per poterlo utilizzare bisogna digitare questo comando [ "figlet" + "la parola/frase" + "|"+ "nc" + "indirizzo IP" + "password"].
