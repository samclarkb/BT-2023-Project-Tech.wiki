## 5 Job Stories
1. Wanneer ik hip-hop albums uit de jaren 90 zoek, wil ik dat kunnen aangeven, zodat ik een overzicht krijg van albums die voldoen aan deze behoefte.
2. Wanneer ik albums zoek van een specifieke hip hop artiest, wil ik zijn naam van artiest kunnen zoeken, zodat ik een overzicht krijg van albums van deze specifieke artiest 
3. Wanneer ik een album leuk/interessant vind, wil ik deze kunnen toevoegen aan mijn favorietenlijst, zodat ik dit album op een later moment gemakkelijk terug kan vinden.
4. Wanneer ik een specifiek album niet kan vinden, wil ik dit album kunnen toevoegen aan de database, om zo andere gebruikers in staat te stellen kennis te maken met dat specifieke album.
5. Wanneer een album mij interessant/leuk lijkt, wil ik in staat zijn om naar de detail pagina te gaan, om meer informatie te vergaren over dat specifieke album.
## Requirements List 
* Een pagina waar de gebruiker zijn favorieten albums kan bekijken
* Een knop waarmee de gebruiker een album aan zijn favorietenlijst kan toevoegen 
* Omschrijving van een album 
* Foto van een album
* Artiest en naam van een album
* Een formulier waar de gebruiker zijn/haar voorkeuren kan opgeven
* Een verzend knop
* Een navigatie balk waar de gebruiker door verschillende pagina's kan navigeren
* Een detail pagina
* Een terug knop 
* Een verwijder knop
* Een resultaten pagina 
* Een _search bar_ waar de gebruiker specifiek kan zoeken naar albums 
* Een _reset_ knop waar de gebruiker de value van de search input kan resetten 
 

## Wireflow
<img src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/wireframeMatchingApp.png' width='100%' />


## Progressive Enhancement uitleg
De kern functionaliteiten van een website moeten het ten alle tijden doen, dat is de gedachte achter progressive enhancement. Niet iedereen beschikt over de mooiste en beste computers/telefoons. Dit betekent dat niet alle fancy functionaliteiten die het op mijn mooie macbook werken, ook werken op andere devices. Precies hierom moet een applicatie dus in lagen opgebouwd zijn. Bepaalde 

De onderste foto illustreert het begrip progressive enhancement:

<img src='https://github.com/samclarkb/Front-end-Blok-tech-/blob/main/progressiveEnhancement.png' width='750px'/>

Een handige website die je kan gebruiken tijdens het maken van een progressive enhanced website, is caniuse.com. Deze website biedt een mooi overzicht van waar bepaalde methods en properties werken binnen het browser landschap. Deze website helpt je dus met het maken van de beste keuzes op het gebied van progressive enhancement.

En ander praktisch voorbeeld van progressive enhancement toevoegen is het gebruik CSS @supports. Sommige CSS properties worden niet ondersteund in bepaalde brouwers. Mocht je toch gebruik willen maken van CSS properties die niet overal ondersteund worden, is het zaak dat je hiervoor een fallback voor schrijft. @supports(display: flex) kijkt in dit geval of de browser display: flex ondersteund. Als dit het geval is wordt de code binnen de curly brackets uitgevoerd. Je kan ook kijken naar of een browser iets niet support. Dit doe je door @supports not() te gebruiken.

De onderstaande code komt uit een vorig project van mij. Hier wordt er dus gecheckt of display: flex wordt ondersteund.

``` css
@supports (display: flex) {
form > fieldset {
	display: flex;
	flex-direction: column;
}
form > fieldset input,
form > fieldset textarea {
	margin-bottom: 1em;
}
br {
	display: none;
}
}
```

## Progressive Enhancement Toepassing
- Ik maak van gebruik van de property _requird_ in mijn input velden om ervoor te zorgen dat de gebruiker alle input velden moet invullen voordat hij/zij het formulier kan versturen. Dit is een functie van HTML, dus ik heb hier geen extra Javascript voor hoeven schrijven.

<img width='247px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/required.png'>

- Ik heb voor verschillende CSS properties een fallback geschreven voor het geval ze het niet doen. Niet iedere CSS porperty werkt in iedere browser. Zo wordt Position: absolute bijvoorbeeld niet ondersteund in een aantal browser, dus heb ik hier een fallback voor geschreven.

``` css
@supports (position: absolute) {
	.detailPage > a {
		position: absolute;
		left: 0;
		top: 0;
		padding-bottom: 1em;
	}

	.detailPage > p:last-of-type {
		padding-bottom: 5em;
	}
}
``` 

<table>
  <tr>
    <td align="center" align="top"><p>If position absolute is supported</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/supportAbsolute.png'></td>
    <td align="center" align="top"><p>Default</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/fallbackSupport.png'></td>
  </tr>
</table>

- Ik heb CSS gebruikt o.a. gebruikt om een ontwerp aan mijn formulier te te voegen. Maar wanneer de CSS is uitgeschakeld is het formulier nog steeds goed leesbaar. Dit komt doordat ik gebruik maak van de elementen _fieldset_ en _legend_ binnen het _form_ element.

<table>
  <tr>
    <td align="center" align="top"><p>CSS</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/CSSActive.png'></td>
    <td align="center" align="top"><p>No CSS</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/CSSInactive.png'></td>
  </tr>
</table>

- Als de gebruiker een voorkeur opgeeft waaraan geen album is gekoppeld, laat de app het onderstaande scherm zien. De app crasht dus niet wanneer er geen match is. 

<img width='247px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/noMatch.png'>

- Met behulp van javascript heb ik ervoor gezorgd dat het icoontje (navigatie balk) van de huidige pagina oplicht. Mocht de gebruiker Javascript uitzetten, lichten de icoontjes niet meer op maar behoudt de navigatie balk wel zijn functie.

```js
// Highlights the icon of the page of where the user is located
if (window.location.href === 'http://localhost:3333/favorites') {
	buttonTwo.classList.add('inActive')
	buttonOne.classList.add('inActive')
	buttonThree.classList.add('inActive')
	buttonFour.classList.add('active')
} else if (window.location.href === 'http://localhost:3333/all') {
	buttonTwo.classList.add('inActive')
	buttonThree.classList.add('active')
	buttonOne.classList.add('inActive')
	buttonFour.classList.add('inActive')
} else if (window.location.href === 'http://localhost:3333/add') {
	buttonTwo.classList.add('active')
	buttonOne.classList.add('inActive')
	buttonThree.classList.add('inActive')
	buttonFour.classList.add('inActive')
} else if (
	window.location.href === 'http://localhost:3333/' ||
	window.location.href === 'http://localhost:3333/results'
) {
	buttonTwo.classList.add('inActive')
	buttonThree.classList.add('inActive')
	buttonOne.classList.add('active')
	buttonFour.classList.add('inActive')
} else {
	buttonTwo.classList.add('inActive')
	buttonOne.classList.add('inActive')
	buttonThree.classList.add('inActive')
	buttonFour.classList.add('inActive')
}
```

<table>
  <tr>
    <td align="center" align="top"><p>Javascript</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/active.png'></td>
    <td align="center" align="top"><p>No Javascript</p><img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/images/inActive.png'></td>
  </tr>
</table>

## Web API
Ik heb de Intersection Observer API geïmplementeerd om lazy loading toe te voegen aan de afbeeldingen van de albums op de overzichtspagina's. Simpel gezegd is de Intersection Observer een API die detecteert welke elementen zich in de huidige viewport bevinden.

```CSS
/* Setting the fallback image as default */

.lazy-background.fallback {
	background-image: url('../images/fallback.png') !important;
}
```

De onderstaande functie wordt uitgevoerd op het moment dat alle HTML en de bijbehorende scripts volledig zijn ingeladen. _Entry_ refereert naar de elemeneten en de _isIntersecting_ kijkt of een element zich bevindt in de viewport. Wanneer _isIntersecting_ true als value heeft verwijderd de functie de fallback image en wordt de album cover ingeladen. 

```JS
document.addEventListener('DOMContentLoaded', () => {
	if ('IntersectionObserver' in window) {
		let lazyBackgroundObserver = new IntersectionObserver((entries, observer) => {
			entries.forEach(entry => {
				if (entry.isIntersecting) {
					entry.target.classList.remove('fallback')
					lazyBackgroundObserver.unobserve(entry.target)
				}
			})
		})

		lazyBackgrounds.forEach(lazyBackground => {
			lazyBackgroundObserver.observe(lazyBackground)
		})
	}
})
```

<img width='250px' src='https://github.com/samclarkb/BT-2023-Project-Tech/blob/main/public/gif/lazyLoad.gif'> 

## Research 

### EJS
EJS is een templating engine voor Javascript die het mogelijk maakt om dynamische data te renderen. Ik heb gekozen voor EJS, omdat ik simpel weg al eens eerder gewerkt heb met EJS en ik het niet nodig vond om een nieuwe templating engine te leren. Met app.set zorg ik ervoor dat ik EJS kan gebruiken. 

```js
app.set('view engine', 'ejs')
``` 
Ik gebruik een for loop, omdat ik meer dan één object uit de data array wil laten zien op de pagina. Data refereert naar de array die ik mee geef in mijn index.js. <%= %> is de syntax die je moet gebruiken om dynamische data in te laden in EJS.

```js
<% for(let i = 0; i < data.length; i++){ %>

<div>
      <p><%= data[i].Title %></p>
      <p><%= data[i].Genre %> | <%= data[i].Year %></p>
</div>

<% } %>
```

Elementen die ik vaker dan één keer gebruik zet ik om in een component. Die componenten voeg ik toe aan de _partials_ folder en deze componenten laad ik vervolgens op de onderstaande manier in.

```js
<%- include('partials/navigation') %>
```

### Mongoose
Nadat je Mongoose hebt geïnstalleerd en een account heb aangemaakt, kan je verbinding maken met de database. Ik zet de url van mijn database in een variable. In deze variable wordt er verwezen naar mijn userName en passWord, deze twee variabelen zijn gedefinieerd in mijn .env file. vervolgens gebruik ik _mongoose.connect_ om een connectie te maken met mijn database. Bij het maken van de verbinding geef ik ook twee options mee. _useNewUrlParser_ omdat de huidige url parser is verouderd en _useUnifiedTopology_ om de nieuwe connection management engine te gebruiken. Wat deze opties precies inhouden weet ik niet, maar ze zijn noodzakelijk om de verbinding met Mongo te maken.

```js
// Mongodb url
const url = `mongodb+srv://${userName}:${passWord}@Database.ymup0ov.mongodb.net/?retryWrites=true&w=majority`

// Making connection with Mongodb
mongoose
	.connect(url, { useNewUrlParser: true, useUnifiedTopology: true })
	.then(() => {
		console.log('connected to MongoDB')
	})
	.catch(e => {
		console.log('error', e)
	})
```
Om iets kunnen doen met de data in de database moet je een schema maken. In dit schema definieer je de types van alle verschillende properties van het object. met _mongoose.model()_ geef je aan naar welke array er gezocht moet worden in de collectie. In mijn geval is dat _Albums_ 

```js
const albumSchema = new mongoose.Schema({
	Title: String,
	Artist: String,
	Genre: String,
	Year: String,
	Image: {
		data: String,
		contentType: String,
	},
	Description: String,
	Like: Boolean,
})

const Albums = mongoose.model('Albums', albumSchema, 'Albums')
```

_Albums_ refereert naar het schema wat ik heb gemaakt in de models.js file. _.find()_ haalt vervolgens de data uit de database op. Als laatst render ik de pagina _results_ en geeft definieer ik data met de data die ik ophaal uit de database. Nu kan ik met het word _data_, data ophalen op de _results_ pagina.

```js
.get('/results', async (req, res) => {
		const fetchAlbums = await Albums.find({})
		res.render('results', { data: fetchAlbums })
	})
```
_.remove()_ is een functie die in dit geval het album met de id van het request verwijderd uit de database. Vervolgens vraag ik alle albums weer op bij de database en geef ik de geüpdatet versie mee aan de pagina: _all_. ik gebruik _.sort({ _id: -1 })_ om de laatst geposte album boven aan de pagina te renderen.

```js
.post('/delete:id', async (req, res) => {
		const deleteAlbum = await Albums.find({ _id: req.params.id }).remove()
		const fetchAlbums = await Albums.find({}).sort({ _id: -1 })
		res.render('all', { data: fetchAlbums })
	})
```

_.findOneAndUpdate()_ is een functie die ik gebruik om een specifiek album te zoeken en de data ervan te veranderen. _$eq:_ kijkt in de geval of de property like _false_ als waarde heeft. Als dit het geval is zet hij de waarde om in _true_ en als dit niet het geval is zet hij de waarde om in _false_.

```js
.post('/favorites:id', async (req, res) => {
		const updateFavorite = await Albums.findOneAndUpdate({ _id: req.params.id }, [
			{ $set: { Like: { $eq: [false, '$Like'] } } },
		])
		// res.redirect(`/${req.originalUrl}}`, { data: updateFavorite })
	})
```

### Multer
Multer is een NPM package die ik gebruik om gebruikers in staat te stellen een album cover  te uploaden. Met _destination_ definieer ik waar de images worden opgeslagen. In dit geval worden de afbeeldingen dus opgeslagen in de images folder die in de public folder staat. Daarna definieer de name van de image. Ik voeg de huidige tijd en datum toe aan de image name om dubbele namen te voorkomen.

```js
// Defing the storage object for Multer
const storage = multer.diskStorage({
	// Giving a destination to the uploaded images
	destination: (req, file, cb) => {
		cb(null, '../../public/images')
	},
	// Giving a file name to the uploaded images
	// Added the current date to make sure their will be no duplicate images name
	filename: (req, file, cb) => {
		console.log('file', file)
		cb(null, Date.now() + '-' + file.originalname)
	},
})
```
Vervolgens stop ik de informatie in een variable met behulp van de _multer()_ functie

```js
const upload = multer({ storage: storage })
```
Tot slot geef ik _upload.single('File')_ mee aan het post request 

```js
.post('/add', upload.single('File'), (req, res) => {
```

### Express ejs layouts
Express ejs layouts is een NPM package die ervoor zorgt dat ik niet hoef aan te geven waar mijn ejs documenten zich bevinden. Het enige wat je moet doen om het te laten werken is het installeren van de module, require de module en zeggen dat je de module wilt gebruiken door middel van app.use

```js
const expressLayouts = require('express-ejs-layouts')
app.use(expressLayouts)
```

 
