```js
ResourceTree.pages('blog')[0].images()
ResourceTree.pages('blog')[0].pages('gallery')
ResourceTree.pages({subdomain: 'labs'}).filter(function(p){return p.data.tags.includes('important')})
ResourceTree.pages('blog', {locale: 'ru'})
```