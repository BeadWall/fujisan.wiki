Principles
----------

1. [Omakase](https://www.youtube.com/watch?v=E99FnoYqoII) Четкое мнение на вещи и конструкцию, расширяемость.
2. Телескопический код, что-то вроде http://www.telescopictext.com/, только код. То есть любой может уточнять код, расширять его, добавляя больше деталей к тексту.
3. Все включено по максимуму, что требуется для легкого создания сайта. Но не навязано, то есть например jQuery включен, но не обязательно его подключать к проекту. Так же включить bootstrap.
4. Основываться на готовых четких библиотеках, избегать изобретать велосипед, избегать [vendor lock](https://ru.wikipedia.org/wiki/%D0%9F%D1%80%D0%B8%D0%B2%D1%8F%D0%B7%D0%BA%D0%B0_%D0%BA_%D0%BF%D0%BE%D1%81%D1%82%D0%B0%D0%B2%D1%89%D0%B8%D0%BA%D1%83)
5. [Convention over configuration](https://en.wikipedia.org/wiki/Convention_over_configuration) почему-то как-то забыт в мире js
6. [RDD](http://tom.preston-werner.com/2010/08/23/readme-driven-development.html)

Inspiration
-----------

- [Middleman](https://middlemanapp.com/)
- [StaticGen](https://www.staticgen.com/)
- [WebStarterKit](https://github.com/google/web-starter-kit/releases/tag/v0.6.1)
- [Ember CLI](http://ember-cli.com/)
- [React Redux Universal Hot Example](https://github.com/erikras/react-redux-universal-hot-example)
- [Koala](http://koala-app.com/)
- [Prepros](https://prepros.io/)

Features
--------

### Base

- [ ] resource tree
- [ ] data
- [ ] yaml frontmatter
- [x] helpers
- [x] chained preprocessors i.e. `.html.md.hbs`, `.js.coffee.ejs`
- [ ] environments
- [x] public
- [ ] vendor
- [ ] bower? or other way to install vendor files
- [ ] tests

### Building html

- [x] pages
- [ ] partials
- [ ] layouts
- [ ] markdown + hbs/ejs
- [ ] dynamic names for pages, i.e. a page for each image in folder X

### Building assets

- [x] sass/less
- [x] coffee/babel
- [ ] js templates
- [ ] favicon
- [ ] postprocesssors
- [ ] js imports solution
- [ ] sourcemaps
- [ ] css changes in screenshots
- [ ] test for pixel perfectness(resemble.js)
- [ ] kss or primer
- [ ] lint

### Else

- [ ] regular perofrmance optimization, i.e. concatination, ref
- [ ] advanced performance optimization, i.e. inline styles + resarch
- [ ] livereload
- [ ] easy deploy
  - [ ] heroku
  - [ ] github pages
  - [ ] openshift
  - [ ] aws?
  - [ ] ipfs
- [ ] environments: production, development, test
- [ ] tests
- [ ] offline first
- [ ] mobile ideas
- [ ] built-in helpers
- [ ] would be cool to be able to have minimial stuff in the beginning, and give ability to write to give something super complex(telescopic code)
- [ ] Default public: 404, robots, humans
- [ ] Fast builds
- [ ] cli
- [ ] Project webpage with decent design
- [ ] RSS
- [ ] Sitemap
- [ ] manifest?
- Consider creating some app like koala 

### Default libs

- [ ] jQuery
- [ ] bootstrap
- [ ] html5boilerplate/mobileboilerplate
- [ ] reboot/normalize, but normalize definitely needs additions like box model

Be aware of
-----------

- [ ] subdomains
- [ ] image resizing into different sizes
- [ ] i18n
- [ ] blogs
- [ ] frontend frameworks
  - [ ] ember
  - [ ] reactjs
  - [ ] angular
- [ ] there should be a beautiful way to manage files, in terms: name, path etc
- [ ] there should be a way to set `alt` according to image name + transliterate the name
- [ ] page related assets
- [ ] sass docs
- [ ] jsdocs
- [ ] [permalinks](https://github.com/assemble/grunt-assemble-permalinks)
- [ ] validation
- [ ] [redirects](https://middlemanapp.com/basics/redirects/)
- [ ] stats/analytics
- [ ] jspm
- [ ] pajax
- [ ] jade templates
- [ ] pug.js