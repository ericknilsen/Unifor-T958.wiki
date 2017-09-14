### Criando uma máquina virtual

1) Instale o [Oracle VirtualBox](http://www.oracle.com/technetwork/pt/server-storage/virtualbox/downloads/index.html)

2) Faça o download do [Lubuntu](http://lubuntu.br.uptodown.com/ubuntu)

3) Crie uma nova máquina virtual e siga os passos para instalação do Lubuntu

4) No terminal, execute os seguintes comandos:

```shell
$ sudo apt-get update
$ sudo apt-get upgrade
$ sudo apt-get install gcc
$ sudo apt-get install make
```

5) Na máquina virtual, acesse o menu Dispositivos -> Inserir imagem do CD dos adicionais para convidado...
 
6) No terminal, navegue até o diretório montado e digite

```shell
$ sudo ./VBoxLinuxAdditions.run
```

7) Reinicie a VM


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

5) Instalação do editor Gedit

```shell
$ sudo apt-get install gedit
```

6) Criação de um cliente para consumir o recurso com base [neste exemplo](https://github.com/ericknilsen/Unifor-T958/tree/master/ClienteWeb)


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

3) Criação de um usuário para acessar exclusivamente o FTP 

- Crie um diretório para compartilhar arquivos:

```shell
$ cd /home
$ sudo mkdir FTP-shared
```

- Adicione um usuário e senha:

```shell
$ sudo useradd -m -s /bin/false userftp
$ sudo passwd userftp
```

- Verifique se o novo usuário foi incluído: 

```shell
sudo gedit /etc/passwd
```

- Edite o arquivo:

```shell
$ sudo gedit /etc/shells
```

- Adicione a linha abaixo no fim do arquivo:

```shell
/bin/false
```

4) Configuração do servidor  

O servidor pode ser configurado editando os parâmetros do arquivo abaixo:

```shell
$ sudo gedit /etc/proftpd/proftpd.conf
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


- Inclua o caminho _/home/FTP-shared_ em _DefaultRoot_

- Em seguida, o servidor FTP deve ser reiniciado:
```shell 
$ sudo /etc/init.d/proftpd restart
```

5) Utilize o cliente _gftp_ para acessar o servidor _proftpd_:
- Máquina: ftp://localhost
- Porta: 21
- Usuário: \<userftp\> ou \<usuário do sistema operacional\>
- Senha: \<senha de userftp\> ou \<senha do sistema operacional\>

**EXERCÍCIO**: Escolha um colega de classe para troca de arquivos entre máquinas distintas. 
OBS: você pode criar um usuário no sistema operacional exclusivo para as credenciais de acesso via FTP, caso não queira fornecer as credenciais do seu usuário.

### SMTP

1) Crie o arquivo _fake_smtp.py_ com o conteúdo:

```python

#!/usr/bin/env python
"""Um servidor SMTP fake."""

import smtpd
import asyncore

class FakeSMTPServer(smtpd.SMTPServer):
    """Servidor fake SMTP"""

    def __init__(*args, **kwargs):
        print "Rodando um servidor fake SMTP na porta 80"
        smtpd.SMTPServer.__init__(*args, **kwargs)

    def process_message(*args, **kwargs):
        pass

if __name__ == "__main__":
    smtp_server = FakeSMTPServer(('localhost', 25), None)
    try:
        asyncore.loop()
    except KeyboardInterrupt:
        smtp_server.close()
```

2) Inicie o servidor:

```shell
$ chmod +x fake_smtp.py
$ sudo ./fake_smtp.py
```

3) Em outra aba do terminal, execute o _DebuggingServer_ para visualizar as respostas do servidor:

```shell
$ sudo python -m smtpd -n -c DebuggingServer localhost:25
```

4) Teste o servidor SMTP:

```
$ telnet localhost 25
Trying 127.0.0.1...
Connected to localhost.localdomain.
Escape character is '^]'.
220 localhost6.localdomain6 Python SMTP proxy version 0.2
HELO localhost
250 localhost6.localdomain6
MAIL FROM: alice@test.com
250 Ok
RCPT TO: bob@test.com
250 Ok
DATA
354 End data with .
subject: Hello
to: bob@test.com
Olá Bob!
.
250 Ok
QUIT
221 Bye
Connection closed by foreign host.
```

### DNS

1) Faça uma consulta a um servidor DNS usando o _nslookup_
- Formato: nslookup -type=\<tipo entrada\> \<domínio\>

```shell
$ nslookup -type=a www.google.com
```

**EXERCÍCIO**: Execute o comando para os outros tipos vistos em sala (MX, NS, CNAME) e interprete os resultados obtidos.


### Socket

1) Baixe os arquivos no [repositório](https://github.com/ericknilsen/Unifor-T958/tree/master/Socket)

2) Altere a variável _ip_ para o endereço ip do servidor

Obs: Obtenha o endereço IPV4 com o comando _ifconfig_

3) Inicie o servidor em um terminal:

```shell
$ python servidorTCP.py
```

4) Abra outro terminal e execute o cliente:

```shell
$ python clienteTCP.py
```

**EXERCÍCIO**: Complemente o exemplo para que o cliente possa enviar várias mensagens ao servidor após o recebimento de cada resposta. 
- Critério de parada: envio do caracter . (ponto final)

Escolha um colega de sala para trocar mensagens entre cliente e servidor
- Forneça ao colega seu endereço ip, obtido através do comando ifconfig
- Faça o servidor mostrar o endereço ip dos clientes que o acessam


### Referências

- [http://jsonplaceholder.typicode.com/](http://jsonplaceholder.typicode.com/)
- https://muffinresearch.co.uk/fake-smtp-server-with-python/