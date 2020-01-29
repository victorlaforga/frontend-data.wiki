## Data opschonen & hergebruiken

Voor mijn applicatie had ik de lengte's nodig van alle objecten binnen mijn categorie. Deze data was erg vies en had heel veel verschillende uitdrukkingen. Hierdoor werd het lastig om alleen de lengte specifiek eruit te halen. Uiteindelijk heb ik met veel struggles een map functie aangemaakt die door alle lengtes heen loopt en alleen de lengte eruit haalt, en op basis van mijn if functies, worden die toegepast.

**Soorten strings die er zijn**

* "l 159 x br 5 x h 3.2 cm"
* "l 176.3 x br 2.8 x h 1.4 cm & speerpunt: l 22.4 x br 2.8 cm"
* "15 x 8,6 x 3,6 cm"
* "Dm 4,8 cm"
* "L 4,5 cm"
* "circa 31,5 x 42,5cm (12 3/8 x 16 3/4in.)"
* "l 223 x br 6 x dikte 2 cm"
* "hoogte 14,5cm, bXd 19,5 x 21,5"
* "l 111 x diam 2.7 cm"
* "zwaard: l 91 x br 12 x dikte 4.6  cm↵schede: l 78,5 x br 63 x h 2,4 cm"
* "diam 11 x h 12.5 cm"

## Mijn clean-up functie

```javascript
export const cleanData = lengthObjects.map(size => {
  size = size.toLowerCase();
  
  // regex expression which matches all characters except in between ()
  size = size.replace(size.match(/\(.*?\)/g), "")
  // regex expression which matches all characters except: l, numbers, '.' , whitespace & x
  size = size.replace(/[^l0-9\d\sx.]/g, "");

  if (typeof size === "string") {
    size = size.replace(/,/g, "."); 

    if (size.match("l")) {
      return size.slice(0, 7).replace(/[^0-9/.]/g, "");
    } 
    if (size.match(/[ˆ(\d|+|\-)]/g) === null) {
        return size.replace(size, "");
    }

    // if first character of string is a number, slice vanaf het 3de character (omdat er geen lengtes zij van meer dan 4 cijfers)
    if (size.charAt(0) != NaN) {
      return size.slice(0, 3);
    }
  }
});
```
## Overige opschoning

Na de functie cleanData heb ik dus een array met allemaal strings en daar binnen in zitten cijfers. Deze strings moet ik omzetten in numbers, dat doe ik in de eerste regel. Vervolgens map ik weer binnen de dataArray om hieruit de titel, foto, & regioNaam te halen, en die in een nieuwe array stoppen.


### Nieuwe array

Daarna heb ik 2 functies in de comments gezet omdat ik in de stappen erna de array met alle lengtes mee geef als object property. En als ik die functies toepas, dan zijn er 200 waardes/numbers weg, waardoor ik ze niet meer kan koppelen aan de nieuwe array met regio, titel en afbeelding. Vandaar dat ik deze functies nog buiten heb gelaten. Een oplossing hiervoor is om het vanuit de restOfDataWithSize te doen.

De functies in de comments verwijderen alle waardes die kleiner zijn dan 3cm of ```NaN``` zijn. 

```javascript
export let dataIntoNumber = cleanData.map(Number);

const restOfData = dataArray.map(item => {
  let newArr = {};
  newArr.title = item.title.value;
  newArr.pic = item.pic.value;
  newArr.regio = item.placeRegioName.value;
  return newArr;
});

// function smallerThan(size) {
//   return size >= 3;
// }

// function ifNan(size) {
//   return !Number.isNaN(size);
// }

// dataIntoNumber = dataIntoNumber.filter(smallerThan, ifNan);

// code gemaakt met behulp van Robert & Eyup
for(let count=0; count < restOfData.length;count++){

  restOfData[count].size = dataIntoNumber[count]
  }

  
export const restOfDataWithSize = restOfData;


```
Ik map eerst door de array om vervolgens alleen de lengte's in een string te krijgen. Daarna vervang ik size door mijn 'standaard' replace functies: zoals to lowercase, replace everything between () & verwijder bepaalde characters.

### Loop

Onderaan heb ik nog een for loop die ervoor zorgt dat alle numbers van dataIntoNumber als property size worden meegeven per object. Hierdoor krijgt elk object een size (wat dus de opgeschoonde data is).