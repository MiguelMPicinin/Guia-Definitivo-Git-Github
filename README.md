# Guia Definitivo de Git e Github

## Criando um Repositorio

- 1º Passo - Instalar o Git (Software de versionamento local)

- 2º Passo - Configurar o Git - (Usar o terminal(Git Bash ou CMD) para configurar )
    - git config --global user.name "UserName"
    - git config --global user.email "meu@email.com"

- 3º Passo - Iniciar meu versionamento dentro da Pasta do Projeto
    - git init ( Comando deve ser executado dentro da pasta do Projeto a ser versionado)

- 4º Passo - Criar um Repositorio Online (Github)
    - Criar na pagina do Github

- 5º Passo - Linkar Meu Repositorio local com meu repositorio online (Git <-> Github)
    -git init
    -git remote add origin https://Link.domeu.repositorio.git
    -git remote get-url origin ( retorna o link do repositorio online)
    -git remote set-url origin +link (Modifica o link do repositorio online)

- 6º Passo - Adicionar Arquivos ao versionamento 
    -git add +nomeDoArquivo
    - git add . (Adiciona todos os arquivos da pasta do projeto)

- 7º Passo - Criar o Commit (Responsavel pelo Versionamento local) 
    - git commit -m "Seu comentario para o versionamento"

- 8º Passo - Sincronização com o GitHub(Mandar para a Nuvem)
    -git push -u  origin main

- 9º Passo - Clonando um Repositorio do GitHub
    -git clone +linkDoRepositorioOnline

- 10º Passo - Autalizar Arquivos Locais com os da Nuvem
    - git pull origin main

## Criando um Versionamento Colaborativo