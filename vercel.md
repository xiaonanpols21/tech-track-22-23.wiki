## Vercel

Voor het deployen van mijn website heb ik [Vercel]( https://vercel.com) gebruikt. 

Voordat je begint met Vercel, doe je in je terminol:

```js
npm run build
```

Door build maakt hij een dist folder waar alle Styles en JS in wordt gezet en meer. Vercel leest dan vanuit de dist folder. Het deployen ging goed maar toen ik de site opende pakte hij mijn data niet en world.html niet. 

De data map moest ik veranderen naar public zodat Vite die ook zou uploaden. World.html moet ook in public. World.html haalde ik later er weer uit.

Het gaat goed met de data maar niet met world.html want de styling neemt hij niet mee. Ik heb een vite.config.js aangemaakt met als volgt:

```js
// vite.config.js
import { resolve } from 'path'
import { defineConfig } from 'vite'

export default defineConfig({
  build: {
    rollupOptions: {
      input: {
        main: resolve(__dirname, 'index.html'),
        world: resolve(__dirname, 'world.html')
      }
    }
  }
})
```

Zo verandert hij ook de links in world.html zodat hij wel de styles pakt. Dus nu is het goed. 