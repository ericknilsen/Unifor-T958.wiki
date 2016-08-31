### HTTP

1) Instalação de um servidor Web

Instale o _nodejs_:
```shell
curl -sL https://deb.nodesource.com/setup_6.x | sudo -E bash -
sudo apt-get install -y nodejs
```

Instale o _json-server_:
```shell
$ sudo npm install -g json-server
```

2) Criação do arquivo _db.json_ para representar uma lista de recursos no servidor

```json
{"livros":[
  {
    "id" : 1,
    "isbn" : "978-0641723445",
    "titulo" : "The Lightning Thief",
    "autor" : "Rick Riordan",
    "preco" : 12.50
  },
  {
    "id" : 2,
    "isbn" : "978-1423103349",  
    "titulo" : "The Sea of Monsters",
    "autor" : "Rick Riordan", 
    "preco" : 6.49
  },
  {
    "id" : 3,
    "isbn" : "978-1857995879",   
    "titulo" : "Sophie's World : The Greek Philosophers",
    "autor" : "Jostein Gaarder",
    "preco" : 3.07
  }
]}
```

3) Execução do servidor

```shell
$ json-server --watch db.json
```

4) Acesso ao recurso

 [http://localhost:3000/livros/1](http://localhost:3000/livros/1)

5) Criação de um cliente para consumir o recurso com base [neste exemplo](https://github.com/ericknilsen/Unifor-T958/tree/master/ClienteWeb)


OBS: Em caso de erro 'promise is not defined' ao realizar uma requsição POST, faça o seguinte:

- Instale o es6-promise:

```script
$ npm install es6-promise --save
```

- Edite o arquivo: _/usr/local/lib/node_modules/json-server/node_modules/lowdb/lib/file-async.js_

- Inclua a linha _require('es6-promise').polyfill()_ no início do arquivo.


**EXERCÍCIO**: Implemente os métodos para atualização e remoção de um recurso, utilizando os verbos PUT e DELETE do HTTP, respectivamente.


### FTP

1) Instalação de um servidor FTP

```shell
$ sudo apt-get install proftpd
```

2) Instalação de um cliente FTP

```shell
$ sudo apt-get install gftp
```

3) Crie um usuário para acessar exclusivamente o FTP (opcional)

```shell
$ sudo useradd -m -s /bin/false usuario_ftp
$ sudo passwd usuario_ftp
```

4) Configuração do servidor (opcional) 

O servidor pode ser configurado editando os parâmetros do arquivo abaixo:
```shell
$ sudo nano /etc/proftpd/proftpd.conf
```

Alguns campos importantes:
```
ServerName    "Nome para o seu servidor"
ServerIdent   on "Mensagem para os usuarios"
ServerAdmin   root@localhost
ServerType    standalone
DefaultRoot   ~
```

- _ServerName_: É o nome do seu servidor. Ex.: Servidor FTP
- _ServerIdent_: É a mensagem que é mostrada quando um usuário tenta se conectar ao servidor.
- _ServerAdmin_: É o e-mail do administrador do servidor.
- _ServerType_: É a forma como o ProFTPD vai executar. Valor inetd: o servidor irá executar apenas quando algum usuário estiver ativo. Valor standalone: o servidor irá executar o tempo todo. 
- _DefaultRoot_: É o diretório que o usuário FTP terá acesso.

Caso o arquivo seja alterado, o servidor FTP deve ser reiniciado:
```shell 
$ sudo etc/init.d/proftpd restart
```


### Referências

- [http://jsonplaceholder.typicode.com/](http://jsonplaceholder.typicode.com/)