# Gebruik maken van js voor calc
Ik heb een berekening gemaakt binnen mijn template met js, hier bereken ik de juiste celcius hoogte. Ook wordt er in dit stuk code gekeken naar vergelijkingen tussen 2 verschillende items uit de API.

## Code (EJS)

``` ejs

<div class="desktop-right">
      <section class="current-weather-block">
            <div class="block--inner">
               <% if (weather.metric === "FAHRENHEIT") { %>
                  <% let converted = Math.floor(weather.temp / 2 / 1.8).toFixed(0); %>
                  <h2><%= converted %> °</h2>
                  <% weatherinfo.forEach(info => { %>
                  <% if (
                     // === (strikte gelijkheid): Controleert of beide operators gelijk zijn
                     (info.minTemp === null || converted >= info.minTemp) &&
                     // && De expressie is waar als beide operators waar zijn
                     (info.maxTemp === null || converted < info.maxTemp)
                  ) { %>
                     <div class="current-detail">
                        <h3><%= info.title.replace('{{ CELCIUS }}', converted) %></h3>
                        <p><%= info.description %></p>   
                     </div>
                  <% } %>
            <% }) %>
                  
               <% } else { %>
                  <h2><%= weather.temp %> °</h2>
                  <% weatherinfo.forEach(info => { %>
                  <% if (
                     // === (strikte gelijkheid): Controleert of beide operators gelijk zijn
                     (info.minTemp === null || weather.temp >= info.minTemp) &&
                     // && De expressie is waar als beide operators waar zijn
                     (info.maxTemp === null || weather.temp < info.maxTemp)
                  ) { %>
                     <div class="current-detail">
                        <h3><%= info.title.replace('{{ CELCIUS }}', weather.temp) %></h3>
                        <p><%= info.description %></p>   
                     </div>
                  <% } %>
            <% }) %>
               <% } %>
         </div>
      </section>

```