# Inhoud
* [Topic uitleg](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#topic-create-a-realtime-support-chat-using-socketio)
* [Socket.IO](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#socketio)
* [Toepassing in het project](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#toepassing)   
   * [Aanvragen van support](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#aanvragen-van-support)
   * [Admin chat overzicht](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#admin-chat-overzicht)
   * [Verzenden van een bericht](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#het-verzenden-van-een-bericht)
   * [Ophalen van verzonden berichten (andere gebruiker)](https://github.com/damianveltkamp/project-tech-team/wiki/Socket/_edit#het-ophalen-van-verzonden-berichten)
* [Bronnen](https://github.com/damianveltkamp/project-tech-team/wiki/socket#Bronnen)

***
## Topic: Create a realtime support chat using Socket.IO

Het idee van het topic is met gebruik van Socket.IO, een chat functie te maken voor op de website van ons project MA Stock. Een gebruiker zou deze (support) chat kunnen gebruiken om bijvoorbeeld vragen te stellen, of advies te kunnen vragen. Vervolgens kan een admin dan deze chats lezen en antwoorden geven op de betreffende vragen.


## Socket.io

Socket.IO is een npm library die real-time, bidirectional en event-based communcatie tussen de server en de client, mogelijk maakt. 
![Socket.io](https://socket.io/images/bidirectional-communication.png)
...
...
...


## Toepassing  

In dit hoofdstuk wordt beschreven hoe we Socket.IO gebruikt hebben in ons project, welke features ermee gemaakt zijn, en hoe deze precies werken.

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

```js
io.on('connection', (socket) => {
  socket.on('joinRoom', (roomID) => {
    socket.join(`custom:${roomID}`);
  });
```

### Het verzenden van een bericht

In het chat form staat de js module `js-hook-module-chat-form`, deze verwijst in main.js naar de functies `sendChatMessage`. Deze functie regelt het versturen van een bericht. 
```js
<div class="support-chat__window" js-hook-module-get-messages></div>
      <form js-hook-module-chat-form>
            <input name="roomID" type="hidden" value="{{userID}}" js-hook-roomid>
            <input name="message" type="text" js-hook-chat-message>
            <button>Send</button>
      </form>
```

In de functie `sendChatMessage` wordt een submit event aangemaakt voor het form, dit event haalt eerst de `roomID` op van de room waar het bericht heen moet, dan wordt de huidige timestamp gegenereerd en de tekst uit het inputveld gehaald. De timestamp en de tekst vormen samen de `message`, en deze message wordt vervolgens ge-emit naar het roomID. 
```js
export function sendChatMessage() {
  const chatForm = document.querySelector('[js-hook-module-chat-form]');
  chatForm.addEventListener('submit', (event) => {
    event.preventDefault();
    const roomID = document.querySelector('[js-hook-roomid]').value;
    const date = new Date();
    const timeString = `${date.getHours()}:${date.getMinutes()} `;

    const message =
      timeString + document.querySelector('[js-hook-chat-message]').value;
    const messageContainer = document.querySelector(
      '[js-hook-module-get-messages]',
    );

    socket.emit('message', { message, roomID });
    const messageElement = createMesageElement(message, 'sender');
    messageContainer.appendChild(messageElement, messageContainer.firstChild);
  });
}
```

De `message` emit wordt op de server afgevangen om het bericht in de betreffende room te broadcasten, en daarna wordt de het bericht nogmaals ge-emit met `send-message`, zodat deze kan worden gebruikt om verstuurde berichten op te halen.
```js
socket.on('message', ({ message, roomID }) => {
    socket.broadcast.to(`custom:${roomID}`).emit('send-message', message);
  });
```

Tot slot moet het bericht nog in de DOM komen om het ook echt op de front-end te kunnen tonen. De message wordt in een div geplaatst waaraan de class `sender` gegeven wordt zodat de berichten in de styling te onderscheiden zijn van elkaar.
```js
// uit sendChatMessage functie
  const messageElement = createMesageElement(message, 'sender');
  messageContainer.appendChild(messageElement, messageContainer.firstChild);
```
```js
function createMesageElement(message, nodeClass) {
  const node = document.createElement('div');
  const textNode = document.createTextNode(message);
  node.classList.add('support__message');
  node.classList.add(nodeClass);
  node.appendChild(textNode);

  return node;
}
```

### Het ophalen van verzonden berichten

Zoals ook bij het verzenden van een bericht wordt er een functie uitgevoerd vanuit de js module `js-hook-module-get-messages`, de functie die uitgevoerd wordt is `getChatMessages`.    

`getChatMessages` vangt de `send-message` emit af van het versturen van een bericht (sendChatMessage), zodat ook dat bericht in de DOM geplaatst kan worden, maar dit keer als `receiver`.
```js
export function getChatMessages() {
  // TODO append html to ontvnager
  socket.on('send-message', (message) => {
    const messageContainer = document.querySelector(
      '[js-hook-module-get-messages]',
    );

    const messageElement = createMesageElement(message, 'receiver');
    messageContainer.appendChild(messageElement, messageContainer.firstChild);
  });
}
```

## Bronnen