# Inhoud
* [HOOFDSTUK](https://github.com/damianveltkamp/project-tech-team/wiki/socket#HOOFDSTUK)
* [Bronnen](https://github.com/damianveltkamp/project-tech-team/wiki/socket#Bronnen)

***
## Topic: Create a realtime support chat using Socket.IO

Het idee van het topic is met gebruik van Socket.IO, een chat functie te maken voor op de website van ons project MA Stock. Een gebruiker zou deze (support) chat kunnen gebruiken om bijvoorbeeld vragen te stellen, of advies te kunnen vragen. Vervolgens kan een admin kan deze chats lezen en antwoorden geven op de betreffende vragen.


## Socket.io

Socket.IO is een npm library die real-time, bidirectional en event-based communcatie tussen de server en de client, mogelijk maakt. 
![Socket.io](https://socket.io/images/bidirectional-communication.png)
...
...
...


## Toepassing  

### Aanvragen van support 

Wanneer een gebruiker is ingelogd met een geverifieërd account, kan hij/zij support aanvragen door op de supportbutton te klikken. 
```js
{% if (role != 'admin') %}
      <section class=".c-support">
        <button data-id="{{userID}}" js-hook-module-support>Support</button>
      </section>
{% endif %}   
```
Deze button beschikt over een js module `js-hook-module-support` die in main.js verwijst naar de `requestSupport` functie van support.js.  
Deze functie ziet er als volgt uit:
```js
export function requestSupport() {
    const supportButton = document.querySelector('[js-hook-module-support]');
    supportButton.addEventListener('click', () => {
        socket.emit('joinRoom', event.target.dataset.id);
    });
}
```
Deze functie emit `joinRoom` en wordt op de server afgevangen als volgt, en laat de gebruiker een room joinen met roomID
```js
io.on('connection', (socket) => {
  socket.on('joinRoom', (roomID) => {
    socket.join(`custom:${roomID}`);
  });
```
### Admin chat-overzicht
Op de admin pagina worden door middel van volgende code alle rooms weergegeven waar een gebruiker die support aan heeft gevraagd in zit.  
```js
{% for room in rooms %}
      <button data-id="{{room}}" js-hook-module-chat>Open chat</button>
{{room}}
```
Deze button beschikt over een js module `js-hook-module-chat` die in main.js verwijst naar de `openChat` functie van support.js. Deze functie maakt voor elke openChatButton een click event aan wat `joinRoom` emit, met het roomID van de room waar de betreffende gebruiker in zit. Bovendien maakt het de chat zichtbaar door `hide` uit de classList te verwijderen.
```js
export function openChat() {
  const openChatButton = document.querySelectorAll('[js-hook-module-chat]');
  const chatContainer = document.querySelector('[js-hook-support-chat]');

  [...openChatButton].forEach((node) => {
    node.addEventListener('click', () => {
      chatContainer.classList.remove('hide');
      const roomidContainer = chatContainer.querySelector('[type=hidden]');
      roomidContainer.value = node.dataset.id;
      socket.emit('joinRoom', node.dataset.id);
    });
  });
}
```
Vervolgens wordt `joinRoom` zoals bij het aanvragen van support ook op de server afgevangen, en zet de gebruiker (in dit geval de admin) in de juiste room.

### Het verzenden van een bericht

### Het ophalen van verzonden berichten

## Bronnen