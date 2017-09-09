# Comandos NoSQL usando Postgres 

### **Atenção !!! Pagina em constante modificação.**

Para entrar no Postgres (comando para o terminal).
`sudo su –l postgres`

Para criar um banco (comando para o terminal).
`createdb nomedobanco`

Para acessar o banco (comando para o terminal).
`psql nomedobanco`

Para criar uma tabela no formato json/jsonb.
`create table nomedobanco ( nomedatabela JSONB );` 

Para inserir dados.
INSERT INTO nomedobanco (nomedatabela) values (‘{"nome":"daniel","idade":34,"altura":"1.71","sexo":"masculino"}’);

Para atualizar os dados.
`UPDATE nomedobanco SET nomedatabela = '{"nome":"dddaniel"}' WHERE nomedatabela ->> 'nome' = 'daniel'`

Para deletar um dado.
`DELETE FROM nomedobanco WHERE (nomedatabela ->> 'nome') = 'José'`

Para pesquisar por um dado especifico.
`SELECT * FROM nomedobanco WHERE nomedatabela ->> 'nome' = 'daniel'`

Para exibir todos os dados do banco.
`SELECT * FROM nomedobanco `