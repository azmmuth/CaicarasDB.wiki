# Comandos NoSQL usando Postgres 

### **Atenção !!! Pagina em constante modificação.**

Para entrar no Postgres (O parâmetro " -l " torna o shell um shell de login).
`sudo su –l postgres`

Para criar um banco.
`createdb nomedobanco`

Para acessar o banco.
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

Para inserir colunas (sql ou json/jsonb).
`alter table dados add column nome_coluna formato_coluna;`

Para deletar colunas.
`alter table nome_tabela drop column nome_coluna;`