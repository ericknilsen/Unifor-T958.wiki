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
