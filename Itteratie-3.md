# Eerste complexe section


## ejs code

```ejs
 <section class="days-block">
      <ol>
      <% let count = 0;
         allcast.forEach(item => { 
         if (count < 5) { 
         count++;  %>
               <li class="full--list">
                  <p class="mobile--view" > 
                        monday 26 dec
                  <p>
                  <ol>
                  <li class="desktop--view" > 
                        monday 26 dec
                  <li>
                        <% if (item.condition.description == "Overcast" ) { %>
                           <i class='bx bxs-cloud-rain' ></i>
                         <% } else { %>
                           <% if (item.condition.description == "Cloudy" ) { %>
                              <i class='bx bxs-cloud'></i>
                            <% } else { %>
                              <i class='bx bxs-sun' ></i>
                            <% } %>
                         <% } %>
                     </li>
                  <% if (item.metric == "CELCIUS") { %>
                     <div>
                        <li> <%= item.minTemp %>°</li>
                        <p>/</p>
                        <li class="bold"> <%= item.maxTemp %>°</li>
                     </div>
                  <% } else { %>
                     <div>
                        <li> °<%= item.minTemp %></li>
                        <p>/</p>
                        <li class="bold"> °<%= item.maxTemp %></li>
                     </div>
                  <% } %>
                     <li> <i class='bx bxs-droplet' style='color:#25c7ff'></i> <%= item.precipitation %></li>
                     <li> <%= item.windDirection %> <i class='bx bx-wind'></i></li>
                  </ol>
               </li>
         <% }}); %>
      </ol>
      
         <section class="days-form">
            <h3>Want to get a daily forecast?</h3>
            <form class="--form">
               <input type="email" placeholder="Enter your e-mailaddress">
               <button type="submit"> Submit </button>
            </form>
         </section>

   </section>

```
