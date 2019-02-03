1. Criar projeto.
  -> cd diretorio pasta do projeto > npm init

2. Inluir depedências ao projeto.
  -> Terminal na pasta do projeto, executar o camando abaixo:
  -> npm install express body-parser mongoose node-restful mongoose-paginate lodash express-query-int pm2 --save
  -> --save diz que as depêndencias serão salvas local e quando o projeto for rodar no servidor, o comando executado configira nosso arquivo package.json.

3. Incluir outra dependência somente no ambiente de desenvolvimento.  
  ->  npm install nodemon --save-dev

4. Criar o arquivo .gitignore no projeto
  -> Incluir no arquivo a excluir das dependências baixadas do node /node_modules  .
  -> Incluir também *.log para não comitar nenhum arquivo de log.
	
5. Criar arquivo de configuração loader.js
  -> incluir a linha para configurar a porta do servidor onde vai rodar o backend, const port = 3003
  -> Incluir linhas de dependências do projeto.
  -> const bodyParser = require('body-parser'); dependência para fazer o parse das requisições.
  -> const express = require('express'); framework do node.
  -> Configurando servidor const server = express();
  -> Configurando o bodyParser para fazer a interpretação dos dados: server.use(bodyParser.urlencoded({ extended: true}))
  -> Configurando o middle para verificar se o corpo da requisição é um json para transformar em um objeto utilizado na aplicação. server.use(bodyParser.json());
  -> Configurando o servidor para ficar excutando na porta 3003 server.listen(port, function() {
    console.log(`BACKEND sendo executado na porta ${port}.`);
})
  -> Rodando o projeto npm run dev.