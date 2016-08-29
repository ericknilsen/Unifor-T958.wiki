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
RequireValidShell  off 
```

- ServerName: É o nome do seu servidor. Ex.: Servidor FTP
- ServerIdent: É a mensagem que é mostrada quando um usuário vai conectar no servidor.
- ServerAdmin: É o e-mail do administrador do servidor.
- ServerType: É a forma que o ProFTPD vai trabalhar.
- DefaultRoot: É o diretório onde o usuário do FTP vai ter acesso.
- RequireValidShell: Diz se o usuário precisa ter um shell válido. Ex.: bash, sh, csh...


Caso o arquivo seja alterado, o servidor FTP deve ser reiniciado:
```shell 
$ sudo etc/init.d/proftpd restart
```
