Pour mimifier le css et le javascript: 
exécuter npm install uglify-js si erreur

wiki du plugin:

https://github.com/markstory/asset_compress/wiki
dans config/asset_compress.ini

[General]
cacheConfig = false
;alwaysEnableController = true

[js]
cachePath = WEBROOT/../tmp/cache/minify/
filters[] = Uglifyjs

[filter_Uglifyjs]
;1) npm install uglify-js -g  2) copier le chemin d'instalation pour l'executable d'uglify
uglify = /home/ubuntu/.nvm/versions/node/v4.4.3/bin/uglifyjs
;chemin por l'exécutable de nodejs
node = /usr/local/bin/node

[css]
cachePath = WEBROOT/../tmp/cache/minify/
filters[] = CssMinFilter

[historique.js]
files[] = modernizr.js
files[] = timeline.js
files[] = highcharts.js
files[] = skel.min.js
files[] = util.js

[historique.css]
files[] = timeline.css
files[] = responsive.css