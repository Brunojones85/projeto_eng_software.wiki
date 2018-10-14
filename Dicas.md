Configuração do ambiente de desenvolvimento: https://gorails.com/setup/ubuntu/18.04

Configuração do RSPEC: https://github.com/rspec/rspec-rails

Configuração do Cucumber: https://github.com/cucumber/cucumber-rails

Entrega Contínua com Ruby on Rails, GitHub, Code Climate, Travis CI e Heroku: https://tasafo.wordpress.com/2014/10/06/entrega-continua-com-ruby-on-rails-github-code-climate-travis-ci-e-heroku/

Integração Heroku: https://devcenter.heroku.com/articles/getting-started-with-rails5

Install Ruby on Rails · Ubuntu Linux: http://railsapps.github.io/installrubyonrails-ubuntu.html


Para que os recursos (javascript, imagens, páginas de estilo CSS) estejam disponíveis no ambiente de produção, é necessário executar:

rake assets:precompile

E versionar os arquivos gerados para que o Heroku consiga encontrá-los.


Dicas para o capybara:

https://gist.github.com/zhengjia/428105