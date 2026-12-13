# Usa exactamente las mismas versiones que GitHub Pages
# para que lo que ves en local sea lo que se publica.
source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins

# Ruby 3.x ya no trae webrick (lo necesita "jekyll serve")
gem "webrick", "~> 1.8"

# Windows no trae datos de zonas horarias
platforms :mingw, :x64_mingw, :mswin, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
