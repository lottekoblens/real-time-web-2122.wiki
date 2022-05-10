Tijdens dit project ben ik gaan leren om een real time app te maken met socket.io. 

Ik merkte dat ik best wel moeite had om het goed onder de knie te krijgen, maar aan de hand van het voorbeeld van de chat die gemaakt is met socket.io ben ik aan de slag gegaan en begon ik het steeds beter te begrijpen. Ik ben data gaan gebruiken en aan de hand van deze data een real time app gaan ontwikkelen, namelijk een spel waarin de spelers moeten raden welke film er wordt weergegeven aan de hand van een afbeelding en beschrijving. Als de speler in de chat de juiste titel stuurt, krijgt deze speler punten. 

Het ophalen van de data ging vrij gemakkelijk nadat ik mijn API key had gevonden. Toen ben ik de data gaan filteren, zodat er alleen film zijn die Engelstalig zijn. Hierna ben ik ervoor gaan zorgen dat er per ronde een nieuwe film getoond zou gaan worden. Dat doe ik op de volgende manier: 

Server-side doe ik het volgende:
```js
 socket.on('userconnect', (nickname) => {
        console.log('user connected')
        io.emit('userconnect', nickname);

        users.push({
            nickname: nickname,
            score: 0,
            id: socket.id
        });
        console.log(users)
        io.emit('scoreboard', (users));
    })

    let movie = {
        img: randomizedData[game].backdrop_path, // get image of the movie
        description: randomizedData[game].overview // get description of the movie
    }

    io.emit('movie', movie);
```

Een probleem waar ik lang tegenaan liep, was dat elke keer als er een nieuwe speler bij kwam dat de connectie opnieuw werd uitgevoerd bij elke speler waardoor uiteindelijk de chat message die een speler stuurde meerdere keren getoond werd. Dit kwam doordat ik de socket connection deed in de route /game. Dus elke keer als deze route werd geladen, werd alles wat in de connection stond opnieuw uitgevoerd. Door de socket connection buiten de route te zetten, was het probleem opgelost.