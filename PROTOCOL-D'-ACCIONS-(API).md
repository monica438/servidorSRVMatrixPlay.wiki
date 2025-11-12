# INTRODUCCIÓ

* Aquesta API permet la comunicació entre el servidor central, els clients de joc i la Raspberry Pi, que mostra la partida en una matriu de  LEDs. La comunicació s’estableix mitjançant WebSocket (WSS).
 
## FLUX D'ACCIONS:
1. El client es connecta al servdor via url amb protocol wss.
2. Al connectar-se,el server rep el nom i envia aquest a la vista d’espera.
3. Quan hi hagin dos jugadors connectats,el server crearà la partida,començant un compte enrere.
4. Al crear la partida, el servidor, enviarà constantment “ServerData”, un objecte JSON que conté les dades de la partida,com ara el  tauler,les posicions i resta.
5. El server actualitzarà la posicio de la bola,enviant-ho a la RPI, per que aquesta mostri els camvis.
6. Quan un jugador fica un gol, s’actualitzarà el missatge corresponent i l'enviarà de nou.
7. Al finalitzar,s’enviarà un missatge de fi de partida,amb el guanyador,el perdedor,i es tornarà els clients a la vista de login.


## GESTIÓ DE MISSATGES:
### Al connectar-se,el nom serà enviat en un missatge JSON al server,per registrar-hi a aquest jugador.
```json
     {
     "type": "setName"
     "value": "NomDelClient"
     }
```

### Quan es connecta, el server enviarà un missatge,que retornarà si la creació ha sigut exitosa o no:

```json
     {
     "_comentari": "Si es exitòs",
     "type" : "RegistreOk"
     "value": "Benvingut, {nom}"
     }


     {
     "_comentari": "Si ha fallat",
     "type"  : "error"
     "value" : "Cos de l'error (Ex: nom buit,nom ja escollit...)"
     }
```

### Quan hi troba dos jugadors, el  server enviarà un missatge als dos clients que hi formen la partida:
```json
     {
     "type": "emparellat"
     "jugador1": "NomJugador1"
     "jugador2": "NomJugador2"
     }
```

### Abans de començar la partida, el servidor envia el compte enrere:
```json
     {
     "type": "countdown"
     "value": 3
     }
```

### Quan començi la partida,el server enviarà un missatge amb tota l'informació necessaria:


```json
     {
     "type": "jocData"
     "estatPartida": "Jugant"
     "Jugadors": ["Jugador1,Jugador2"]
     "board": [
       [0, 0, 0, 0, 0, 0, 0, 0],
       [0, 1, 0, 0, 0, 0, 0, 0],
       [0, 1, 0, 0, 0, 0, 0, 0],
       [0, 1, 0, 3, 0, 0, 0, 0],
       [0, 0, 0, 0, 0, 0, 2, 0],
       [0, 0, 0, 0, 0, 0, 2, 0],
       [0, 0, 0, 0, 0, 0, 0, 0],
       [0, 0, 0, 0, 0, 0, 0, 0]
     ],
     "J1Punts": "1"
     "J2Punts": "0"
     "objectsList": [
      {"id":"Pala1","x":0,"y":3,"cols":1,"rows":3,"color":"RED"},
      {"id":"Pala2","x":7,"y":3,"cols":1,"rows":3,"color":"BLACK"},
      {"id":"Bola0","x":4,"y":4,"cols":1,"rows":1,"color":"WHITE"}
  ]
     }
```

### CLARIFICACIONS:
* 0: es buit
* 1: es la pala vermella
* 2: es la pala negre
* 3: es la pilota

### Al acabar la partida,s'enviarà un missatge als jugadors d'aquesta:
```json
     {
     "type": "PartidaFinalitzada"
     "guanyador": "nomGuanyador/EMPAT"
     }
```
