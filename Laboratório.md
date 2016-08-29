### FTP

1) Instalação de um servidor FTP

```shell
$ sudo apt-get install proftpd
```

2) Instalação de um cliente FTP

```shell
$ sudo apt-get install gftp
```

3) Crie um usuário para acessar exclusivamente o FTP

```shell
$ sudo useradd -m -s /bin/false usuario_ftp
$ sudo passwd usuario_ftp
```