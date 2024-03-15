# Routes
Ik gebruik tot zover 2 routes op mijn pagina's, ```/``` en ```/detail/:id```
```js
app.get('/', function (request, response) {
    fetchJson(apiItem).then((items) => {
        response.render('homepage',{
            items: items.data,
            data: items.data,
        })
    })
})
```

```js
app.get('/detail/:id', function(request, response){
    fetchJson(apiItem + '?filter={"id":' + request.params.id + '}').then((items) => {
        response.render('detail', {
            items: items.data
        });
    })
})
```

# Partials
<img width="259" alt="Screenshot 2024-03-15 at 08 47 22" src="https://github.com/rutgerkock/server-side-rendering-server-side-website/assets/114153177/c5cfe536-1d11-4aba-9620-e930a15cd29a">

Ik heb tijdens dit project gewerkt met een partials mapje, dit heb ik gebruikt om componenten in te bewaren die ik kan hergebruiken. Op mijn 'main_page' gebruik ik verschillende keren een caroussel component, dat ik een enkele keer heb gebouwd. Ik heb dit als EJS template omgebouwd en vervolgens in mijn main bestand opgeroepen door middel van een ``` <%- include('./partials/section.ejs' ```. Ik heb de data in het onderbestaande bestand voor de verschillende secties als volgt ingevuld:

```ejs
<section class="main_sections">
    <article>
        <%- include('./partials/section.ejs', { 
            data: data, 
            item: 'book', 
            listClass: 'boeken_lijst', 
            scrollAmount: 200,             
            title: 'Jouw recent bekeken leeslijst: ',
            title_span: "boeken",
            description: "Deze boeken heb je toegevoegd aan jouw leeslijst en wil je ooit nog lezen!",
            linkText: 'Bekijk Leeslijst' }) %>
    </article>
</section>
```

```ejs
<div>
    <h2><%= title %> <span> <%= title_span %> </span></h2>
    <p>
        <%= description %>
    </p>
    <a href="#"><%= linkText %></a>
</div>

<div class="buttons">
    <button onclick="scrollList('left', '<%= listClass %>', 200)">⬅️</button>
    <button onclick="scrollList('right', '<%= listClass %>', 200)">➡️</button>
</div>

<ul class="<%= listClass %>">
    <% data.filter(dataItem => dataItem.item_type === item).forEach(filteredItem => { %>
        <li onclick="window.location.href='./detail/<%= filteredItem.id %>'">
            <img src="https://fdnd-agency.directus.app/assets/<%= filteredItem.afbeelding %>" alt="<%= filteredItem.title %> Image">
            <div>
                <h3><%= filteredItem.title.length > 22 ? filteredItem.title.slice(0, 22) + '...' : filteredItem.title %></h3>
                <p><%= filteredItem.auteur %></p>
            </div>
        </li>
    <% }); %>
</ul>
```


Iets dat ik tijdens een volgend object anders zou willen doen is het noteren van de CSS voor mijn componenten. Momenteel doe ik dit in een groot bestand dat ik ook gebruik voor mijn 'main_page', om het overzicht te bewaren denk ik dat het een handig idee is om de styling van de componenten in losse CSS bestanden te doen, en mijn 'main' CSS bestand te gebruiken voor de opbouw van de pagina's, met die elementen. 