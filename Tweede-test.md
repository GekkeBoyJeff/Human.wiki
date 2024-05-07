# Resultaten uit tweede test

## Werkzaamheden vooraf

### OpenAI text to speech
Voor het maken van de tweede test heb ik mij verdiept in het gebruiken van chatGPT als hulpmiddel. Echter kreeg ik dit niet goed werkend voor de test. Het ging mij met name over de informatie die zij zocht op websites omdat deze informatie vaak niet helder werd aangegeven. Denk hierbij aan het opzoeken van een locatie waar je speciale fietsen in Amsterdam kan parkeren. De website van Amsterdam bied hier geen duidelijke informatie over.
Helaas heb ik dit niet goed kunnen aanvullen met informatie vanuit chatGPT omdat deze informatie erbij verzon dat niet bestond. (Zie code hieronder)

```js
async function OpenaiFetchAPI(userContent) {
    console.log("Calling GPT3 with user content:", userContent);

    const url = "https://api.openai.com/v1/chat/completions";
    // const url = "https://api.openai.com/v1/assistants"
    const bearer =
        "Bearer " + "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";

    const body = JSON.stringify({
        model: "gpt-3.5-turbo",
        temperature: 1,
        top_p: 1,
        max_tokens: 2048,
        "messages": [
            {
                "role": "system",
                "content": "Je bent een behulpvolle assistent die vragen beantwoordt over het web. Wees uitgebreid, duidelijk en vriendelijk mogelijk en probeer de vragen zo goed mogelijk te beantwoorden met heel veel informatie en details over de vraag. Dus als iemand vraagt om een locatie, geef aan waar, biedt details over de plek inclusief dingen waar ze voor uit moet kijken. Je spreekt mij aan als Nicolette. Je houdt rekening met het feit dat ik een oude vrouw ben, slecht te been ben en dus in een rolstoel zit en dat ik geen computermuis kan gebruiken waardoor ik alles met een tekentablet moet doen"
            },
            {
                "role": "user",
                "content": userContent
            }
        ],
    });

    const response = await fetch(url, {
        method: 'POST',
        headers: {
            'Content-Type': 'application/json',
            Authorization: bearer,
            // 'OpenAI-Beta': 'assistants=v1',
        },
        body,
    });

    const data = await response.json();
    console.log(data); // Bevat de response van de OpenAI API
    console.log(data.choices[0].message.content); // Bevat de response van de OpenAI API
}
```

Zelfs met het expliciet aangeven wat chatGPT moest terug geven kreeg ik niet de response die ik wou hebben. 
Deze waren:
* Afgekapt ookal heb ik de token length heel hoog gezet.
* Hadden met wat compleet anders te maken.
* Gaf geen duidelijke informatie.

### Gebruikersvriendelijkheid
Gezien het feit dat Nicolette wat ouder is en soms moeite heeft met dingen bijvoorbeeld te lezen vanwege bijvoorbeeld de tekstgrootte heb ik knoppen gemaakt die de teksten groter en kleiner kunnen maken. Deze data sla ik lokaal op in haar local storage
```js
let currentFontSize = parseInt(localStorage.getItem('fontSize')) || 16;
const maxFontSize = 64;

enlarge.addEventListener('click', () => {

    currentFontSize += 8;
    if (currentFontSize >= maxFontSize) {
        currentFontSize = maxFontSize;
    }

    document.querySelector('main').style.fontSize = `${currentFontSize}px`;
    localStorage.setItem('fontSize', currentFontSize);
});
```

## De test.

![](https://raw.githubusercontent.com/GekkeBoyJeff/Human/main/image2.png)

Bij de tweede test heeft Nicolette met mijn prototype kunnen spelen. Dit was **één grote ramp**.
Uit de eerdere tests en informatie bleek dat Nicolette wel kun drukken op elementen, echter bleek dat niet zo te zijn uit mijn nieuwe test. 

* Het ging fout bij het selecteren van de tekst. In plaats van dat zij drukt, sleept ze over een element heen waardoor mijn applicatie compleet niet functioneerde zoals gedacht. Soms drukt ze ook twee keer per ongeluk achter elkaar waardoor dat ook als selectie word gezien.
* Mijn tekst vergroten en verkleinen werkte niet optimaal waardoor de tekst direct naar 64 pixels sprong.

### De positieve resultaten uit de test
* Het groter en kleiner maken van de tekst vond ze wel fijn.
* Het klipbord idee vond ze geweldig maar miste extra deelfunctionaliteit naar bijvoorbeeld facebook.
* De thema switcher was ze heel blij mee.
