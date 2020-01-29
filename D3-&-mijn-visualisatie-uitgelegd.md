# D3
![](https://user-images.githubusercontent.com/37700441/68938216-2ed29000-079e-11ea-96cf-82ac3e3cd31d.png)

D3 is een javascript library die je helpt om data in HTML en CSS te implementeren. Het is ontwikkeld door 3 personen: Michael Bostock, Jeffrey Heer, Vadim Ogievetsky. Het zijn alle 3 software engineers die zich bezig houden met data & visualisaties daar om heen. Eerste release was in 2011. Op dit moment is hun laatste update 2/3 maanden geleden, dus het wordt wel bijgehouden.

_Bron: https://nl.wikipedia.org/wiki/D3.js_

## Mijn D3 visualisatie

Hieronder is mijn D3 visualisatie te zien in code. Elke keer data ik append gebruik wordt er daarbinnen een nieuw object gemaakt. 

### Tooltip & setup
Voordat we beginnen met de data, heb ik eerst een tooltip gemaakt, en ook de lengtes van de svg gegeven, hierbij komt ook een schaal bij kijken.

```javascript
let tooltip = d3
      .select("#content")
      .append("div")
      .style("position", "fixed")
      .style("visibility", "hidden");
    const width = 100000;
    const height = 500;
    const barWidth = 70;
    const barOffset = 5;

    const yScale = d3
      .scaleLinear()
      .domain([
        0,
        d3.max(data, function(d) {
          return d.size;
        })
      ])
      .range([0, height]);
```

### Rechthoeken
Vervolgens maken we de rechthoeken aan en geven we ze de data mee, ook geven we elke rechthoek een class "bar" mee. Daarbij hoort een lengte en een breedte natuurlijk. Breedte heb ik hetzelfde gehouden voor elke rechthoek, Dit omdat het alleen om de lengte gaat van de rechthoeken, en niet om de breedte.

```javascript
svg
      .selectAll("rect")
      .data(data)
      .enter()
      .append("rect")
      .attr("class", "bar")
      .attr("x", function(d, i) {
        return i * (barWidth + barOffset);
      })
      .attr("y", function(d) {
        return height - d.size;
      })
      .attr("width", barWidth)
      .attr("height", function(d) {
        return d.size;
      })
```
### Lengte op de rechthoek
De volgende code zorgt ervoor dat er op elke rechthoek een tekstvak wordt aangemaakt, en dat hierbij de lengte van het bijbehorende object wordt meegegeven.

```javascript
svg
      .selectAll("text")
      .data(data)
      .enter()
      .append("text")
      .attr("class", "label")
      .text(function(d) {
        return d.size;
      })
      .attr("text-anchor", "middle")
      .attr("x", function(d, i) {
        return i * (barWidth + barOffset) + 37;
      })
      .attr("y", function(d) {
        return height - (d.size + 4);
      })
      .attr("font-family", "sans-serif")
      .attr("font-size", "20px")
      .attr("fill", "white");
      
```

## Update functie
Hierbij zal ik mijn update functie opdelen in verschillende stappen en daarbij uitleg geven.
```javascript
function update() {
    let currentContinent = this.value;
    console.log(currentContinent)
    let newdata = data;
    
    function sort(data) {
      if(currentContinent === "lowToHigh"){
        return data
        .sort(function(x, y){
          return d3.ascending(x.size, y.size);
        });
      } else if(currentContinent === "highToLow") {
        return data
        .sort(function(x, y){
          return d3.descending(x.size, y.size);
        });
      } else if(currentContinent === "all" || currentContinent === "Oceanië" || currentContinent === "Amerika" || currentContinent === "Afrika" || currentContinent === "Eurazië" || currentContinent === "Azië") {
        return data.filter(d => d.continent === currentContinent);
      }
    }
    newdata = sort(data);
    
    let rectangles = svg
      .selectAll("rect")
      .data(newdata);

    rectangles.exit()
      .remove();

    let rectangleEnter = rectangles.enter(); 

    rectangleEnter.append("rect").merge(rectangles)
    .attr("class", "bar")
    .attr("x", function(d, i) {
      return i * (barWidth + barOffset);
    })
    .attr("y", function(d) {
      return height - d.size;
    })
    .attr("width", barWidth)
    .attr("height", function(d) {
      return d.size;
    })
    .on("click", d => {
      tooltip
        .style("visibility", "visible")
        .append("h3")
        .text(d.title)
        .style("font-family", `'Josefin Sans', sans-serif`)
        .append("p")
        .text("Regio: " + d.regio)
        .append("img")
        .attr("src", d.pic);
    })
    .on("mouseout", d => {
      tooltip.style("visibility", "hidden");
      if (d.size == d.size) {
        d3.select("h3").remove();
      }
    });

    rectangles.selectAll("rect")
    .attr("x", function(d, i) {
      return i * (barWidth + barOffset);
    })
    .attr("y", function(d) {
      return height - d.size;
    })
    .attr("width", barWidth)
    .attr("height", function(d) {
      return d.size;
    })
    .on("click", d => {
      tooltip
        .style("visibility", "visible")
        .select("h3")
        .text(d.title)
        .style("font-family", `'Josefin Sans', sans-serif`)
        .select("p")
        .text("Regio: " + d.regio)
        .select("img")
        .attr("src", d.pic);
    })
    .on("mouseout", d => {
      tooltip.style("visibility", "hidden");
      if (d.size == d.size) {
        d3.select("h3").remove();
      }
    });

    let text = svg
      .selectAll("text")
      .data(newdata)

    text.exit().remove();

    let textEnter = text.enter()

    textEnter.append("text")
      .merge(text)
      .text(function(d) {
        return d.size;
      })
      .attr("text-anchor", "middle")
      .attr("x", function(d, i) {
        return i * (barWidth + barOffset) + 37;
      })
      .attr("y", function(d) {
        return height - (d.size + 8);
      });
      
    text.selectAll("text")
    .text(function(d) {
      return d.size;
    })
    .attr("text-anchor", "middle")
    .attr("x", function(d, i) {
      return i * (barWidth + barOffset) + 37;
    })
    .attr("y", function(d) {
      return height - (d.size + 8);
    });
    }

  document.getElementById("lowToHigh").addEventListener("click", update);
  const options = document.querySelector('#option');
  options.addEventListener('change', update);

  document.getElementById("highToLow").addEventListener("click", update);
  });
}
```

## Function sort

In deze functie kijk ik eerst naar this.value. In mijn geval kan de value zijn die ik de dropdown heb meegegeven, of de value van de knoppen.

#### D3 ascending & descending
Daarna maak ik een nieuwe functie aan genaamd sort, hierin kijk ik of de value overeenkomt met de value waarop geklikt is. Als het bijvoorbeeld de value lowToHigh is, wordt de data doormiddel van d3.ascending, van laag naar hoog gezet. Dit is een sort functie die bij D3 hoort.

#### Continenten
In de laatste else if kijk ik naar de verschillende continenten, als this.value overeenkomt met het continent van het object, dan worden ze daarop gefilterd. Dus als ik Amerika selecteer dan worden alle objecten die niet uit Amerika komen, weg gefilterd. Spreekt voor zich.

![](https://user-images.githubusercontent.com/37700441/73392274-c0e83000-42d9-11ea-89cd-336ce643ebe3.png)

```javascript
let currentContinent = this.value;
    console.log(currentContinent)
    let newdata = data;
    
    function sort(data) {
      if(currentContinent === "lowToHigh"){
        return data
        .sort(function(x, y){
          return d3.ascending(x.size, y.size);
        });
      } else if(currentContinent === "highToLow") {
        return data
        .sort(function(x, y){
          return d3.descending(x.size, y.size);
        });
      } else if(currentContinent === "all" || currentContinent === "Oceanië" || currentContinent === "Amerika" || currentContinent === "Afrika" || currentContinent === "Eurazië" || currentContinent === "Azië") {
        return data.filter(d => d.continent === currentContinent);
      }
    }
    newdata = sort(data);
```

#### Exit & remove
In dit stukje code schrijven we eerst newdata over, de data die uit de functie komt (sort(data)). Daarna maken we een nieuwe variable aan genaamd rectangles, aan deze rectangles geven we de newdata mee, ipv de oude data.
Vervolgens worden alle rectangles die niet uit de sort functie komen verwijderd door middel van de exit() en remove() methodes.

#### Merge
Daaronder wordt een weer een nieuwe variable gemaakt genaamd rectangleEnter, hier wordt weer de newdata teruggezet door middel van enter. Vervolgens wordt rectangleEnter gemerged met rectangles om 2 array's samen te voegen tot 1. Dit onderdeel heb ik samen met Chazz gemaakt.
```javascript
newdata = sort(data);
    
    let rectangles = svg
      .selectAll("rect")
      .data(newdata);

    rectangles.exit()
      .remove();

    let rectangleEnter = rectangles.enter(); 

    rectangleEnter.append("rect").merge(rectangles)
    .attr("class", "bar")
```

### Text 
Hieronder gebeurt hetzelfde als wat ik met de rechthoeken doe.
```javascript
let text = svg
      .selectAll("text")
      .data(newdata)

    text.exit().remove();

    let textEnter = text.enter()

    textEnter.append("text")
```

### Event listener
In dit stukje code selecteer ik beide knoppen & options en geef ik ze de update functie mee bij het selecteren van een optie of klikken op een knop.

```javascript
document.getElementById("lowToHigh").addEventListener("click", update);
  const options = document.querySelector('#option');
  options.addEventListener('change', update);

  document.getElementById("highToLow").addEventListener("click", update);
```