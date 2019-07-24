## Para distribuições Linux derivadas do Debian, como Ubuntu ou Linux Mint

Existem pelo menos quatro formas diferentes de instalar o CodeBlocks no Linux. Em ordem de dificuldade:

- Instalar via Central de Software

Abrir a loja de aplicativos do sistema, procurar pelo CodeBlocks, instalar.

- Se a sua distribuição possui o flatpak:

```
$ sudo flatpak install flathub org.codeblocks.codeblocks
```

- Instalar via repositório da distribuição (geralmente, a versão 16.01)

```
$ sudo apt update
$ sudo apt install codeblocks codeblocks-contrib
```
- Instalar a versão para download da página web (versão 17.12)

Fazer download do arquivo comprimido: [Download](https://www.fosshub.com/Code-Blocks.html?dwl=codeblocks_17.12-1_amd64_stable.tar.xz)

No diretório onde foi feito o download:

```
$ mkdir codeblocks
$ tar -xf codeblocks_17.12-1_amd64_stable.tar.xz -C codeblocks
$ cd codeblocks
$ dpkg -i *.deb
```
