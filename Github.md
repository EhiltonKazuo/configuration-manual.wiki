# Notas importantes
## Comandos
### Criação do projeto
git init : pega o projeto novo do computador e cria um repositório local do git
### Usar um projeto existente
git clone \<url> : pega o projeto do repositório remoto para colocá-lo no seu computador. 
### Gerais
git status : mostram as informações realizadas na branch atual

git remote \<comando> \<flag>: 
* -v : lista todos os repositórios remotos;
* add \<nome> \<url> : adiciona um repositório remoto com o apelido, geralmente chamado de origin com a respectiva url.

git config: 
* --list : mostra todas as configurações (sistema, usuário e projeto)
* --system : mostra a configuração do sistema
* --global : mostra a configuração do usuário
* --local: mostra a configuração local. Essa flag é inserida por padrão, caso seja omitida. 

## Configurando o git config
Abra o terminal e digite o comando **git config --global --edit**.

Por default, mostrará o editor padrão sem nenhuma interface gráfica como o vim, por exemplo.  Para mudá-lo, use o comando **git config --global core.editor \<nome-do-editor>**.

VS Code:

```
git config --global core.editor code
```

Caso não exista o \[user] na configuração. Adicione o seu nome e seu email.

```
[user]
	email = Seu email
	name = Seu nome
```

Serve para identificar os commits realizados.