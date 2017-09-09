# Comandos para o MongoDB NoSQL

### ATENÇÃO !!! Pagina em constante modificação.

[Fonte dos comandos aqui.](https://www.tutorialspoint.com/mongodb/index.htm)

**Create:**

Criar um banco
`use nomedobanco`
fazendo isso irá criar um banco caso não tenha, se já tiver irá entrar nele.

Criar uma Collection (tabela):
`db.createCollection("nome_tabela")`
-Assim que inseri um dado a uma collection ela já é criada.

`db.ddd.renameCollection("vendas")`
-Para renomear uma tabela.

Exportar banco de dados:
`mongoexport --db test --collection traffic --out traffic.json`

Importar o banco de dados:
`mongoimport --db users --collection contacts --file contacts.json`

`mongoimport --db nomedodb --collection nomedacollection nomedump.json`

**Inserir Dados:**

1° Modo básico 

`db.nomedacollection.insert({nome:”José”,idade: 33})` 
 
Para inserir os dados no Mongo não é preciso definir quantos campos terá a tabela(collection) nem os tipos dos campos nem o tamanho de cada campo.

2° modo para inserir através de variaveis
1. Criar a variável: `var json = {name: "Ednilson"};`
2. Chamar a função insert passando como parâmetro a variável criada anteriormente: `db.colecao.insert(json)`.

3°  modo para inserir através de Arrays
`var array = [{name: "Anderson Silva", age: 45}, {name: "Chris Weidman", age: 25}, {name: "Eli Manning", age: 28}]`. E então chamar a função `insert:db.colecao.insert(array)`

Também pode usar o SAVE caso já tenha uma variavel ou array criado `db.colecao.save(array)` 

**Pesquisar:**

`db.nomedacollection.find()`
tem inúmeras maneiras de usar o FIND e eu não vi quase nada ainda (use .pretty na frente pra alinhar os resultados )

**Remove(Delete)**

`db.mycol.remove()`
irá remover todos os documentos da coleção
`db.nomedacollection.remove({nome:”José”})`
irá remover todos “José” da collection
`db.nomedacollection.remove({nome:”José”}, {justOne:true})`
irá remover o primeiro “José” da collection

**Update:**

`db.nomedacollection.update({nome:”Jose”},{$set:{idade:30}})`
irá adcionar a idade ao “José”, no update caso não tenha um campo ele será criado ou se não tiver nenhum registro ainda, ele funcionará como um insert.

Use $UNSET para remover campos
`db.nomedacollection.update({nome:”Jose”},{$unset:{nome:jose}}`

Use $SINC para adicionar um remover um valor do campo
`db.nomedacollection.update({nome:”Jose”},{$sinc:{idade:2}}`
`db.nomedacollection.update({nome:”Jose”},{$sinc:{idade:-2}}`

**Like:**

find({nomecampo:/dados/i})
retorna os “dados” do jeito que estiverem no banco, maiúsculo ou minusculo, e auto completa a busca.