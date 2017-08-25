# MongoDB Community

[Fonte da instalação aqui.](https://www.mongodb.com/?_ga=2.138263856.1674024154.1503617498-395469792.1503617498)

**Instalação**

1 - Importe a chave pública usada pelo sistema de gerenciamento de pacotes. 

As ferramentas de gerenciamento de pacotes Ubuntu (ie dpkge apt) garantem consistência e autenticidade do pacote exigindo que os distribuidores assinem pacotes com chaves GPG. Emita o seguinte comando para importar a chave GPG pública do MongoDB :

`sudo apt-key adv --keyserver hkp://keyserver.ubuntu.com:80 --recv 0C49F3730359A14518585931BC711F9BA15703C6`

2 - Crie um arquivo de lista para o MongoDB.

Crie o /etc/apt/sources.list.d/mongodb-org-3.4.listarquivo de lista usando o comando apropriado para sua versão do sistema.
Exemplo Ubuntu 16.04 debian amd64

`echo "deb [ arch=amd64,arm64 ] http://repo.mongodb.org/apt/ubuntu xenial/mongodb-org/3.4 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-3.4.list`

3 - Atualize o banco de dados do pacote local. 

Emita o seguinte comando para recarregar o banco de dados do pacote local:

`sudo apt-get update`

4 - Instale os pacotes MongoDB. 

Instale a versão estável mais recente do MongoDB. 

Emita o seguinte comando:

`sudo apt-get install -y mongodb-org`

***

**RUN - Run MongoDB Community Edition**

A maioria dos sistemas operacionais Unix-like limita os recursos do sistema que uma sessão pode usar. Esses limites podem afetar negativamente a operação do MongoDB. Consulte Configurações ULIMIT UNIX para obter mais informações.

A instância do MongoDB armazena seus arquivos de dados /var/lib/mongodb e seus arquivos de log /var/log/mongodbpor padrão e é executado usando a mongodb conta de usuário. Você pode especificar diretórios alternativos de log e arquivos de dados em /etc/mongod.conf. Veja systemLog.path e storage.dbPathpara obter informações adicionais.

Se você alterar o usuário que executa o processo MongoDB, você deve modificar os direitos de controle de acesso para os diretórios /var/lib/mongodbe /var/log/mongodbpara dar acesso a esses diretórios.

1 - Inicie MongoDB. 
Emita o seguinte comando para começar mongod:

`sudo service mongod start`

2 - Verifique se o MongoDB começou com sucesso 
Verifique se o mongodprocesso começou com sucesso, verificando o conteúdo do arquivo de log /var/log/mongodb/mongod.log para uma leitura de linha

[Initandlisten] aguardando conexões na porta <porta>
Onde <port>é a porta configurada /etc/mongod.conf, 27017por padrão.
	Apenas leia o log:
	
`tail /var/log/mongodb/mongod.log`

3- Pare MongoDB. 
Quando necessário, você pode interromper o mongod processo ao emitir o seguinte comando:

`sudo service mongod stop`

***

**REMOVE - Desinstalar MongoDB Community Edition**

Para remover completamente o MongoDB de um sistema, você deve remover os aplicativos MongoDB, os arquivos de configuração e os diretórios que contenham dados e logs. A seção a seguir orienta você nas etapas necessárias.

ATENÇÃO
Este processo irá remover completamente o MongoDB, sua configuração e todos os bancos de dados. Esse processo não é reversível, portanto, assegure-se de que toda a sua configuração e os dados sejam copiados antes de prosseguir.

1 - Pare MongoDB. 
Pare o mongodprocesso, emitindo o seguinte comando:

`sudo service mongod stop`

2 - Remova pacotes. 
Remova todos os pacotes MongoDB que você instalou anteriormente.

`sudo apt-get purge mongodb-org *`

3 - Remova os diretórios de dados. 
Remova os bancos de dados e arquivos de log do MongoDB.

`sudo rm -r / var / log / mongodb`
`sudo rm -r / var / lib / mongodb`