# Welcome to the gw2Api.js wiki!

Basic syntax:
```
var ep = gw2Api.endpoints.<code>,
    params = ep.getParameters();
params.page = 0;
ep.get(params).then(function(response){
  var data, headers;
  data = response.data;
  headers = response.headers;
};

```
Available Endpoints:
<table>
<thead>
<tr><th>code</th><th>authenticated</th><th>parameters</th></tr>
</thead>
<tbody>
<tr><td>account.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>account.bank.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>account.dyes.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>account.materials.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>account.skins.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>account.wallet.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>build.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/CommonParams">CommonParams</a></td></tr>
<tr><td>characters.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsAuthParams">IdsAuthParams</a></td></tr>
<tr><td>characters.inventory.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/CharacterParams">CharacterParams</a></td></tr>
<tr><td>characters.equipment.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/CharacterParams">CharacterParams</a></td></tr>
<tr><td>colors.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>commerce.exchange.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/CommonParams">CommonParams</a></td></tr>
<tr><td>commerce.exchange.coins.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/QuantityParams">QuantityParams</a></td></tr>
<tr><td>commerce.exchange.gems.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/QuantityParams">QuantityParams</a></td></tr>
<tr><td>commerce.listings.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>commerce.prices.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>commerce.transactions.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.current.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.current.buy.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.current.sell.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.history.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.history.buy.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>commerce.transactions.history.sell.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>currencies.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>continents.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>floors.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/FloorParams">FloorParams</a></td></tr>
<tr><td>regions.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/RegionParams">RegionParams</a></td></tr>
<tr><td>maps.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/MapParams">MapParams</a></td></tr>
<tr><td>sectors.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/SectorParams">SectorParams</a></td></tr>
<tr><td>pois.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/PoiParams">PoiParams</a></td></tr>
<tr><td>pvp.games.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>pvp.stats.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>tasks.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/TaskParams">TaskParams</a></td></tr>
<tr><td>files.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>items.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>materials.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>quaggans.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>recipes.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>recipes.search.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/RecipeSearchParams">RecipeSearchParams</a></td></tr>
<tr><td>specializations.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>skins.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>tokenInfo.url</td><td>true</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/AuthParams">AuthParams</a></td></tr>
<tr><td>traits.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
<tr><td>worlds.url</td><td>false</td><td><a href="https://github.com/dyanarose/gw2Api.js/wiki/IdsParams">IdsParams</a></td></tr>
</tbody>
</table>
