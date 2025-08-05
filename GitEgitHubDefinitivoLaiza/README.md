# Guia Definitivo sobre GIT e GITHUB

## Preparação Inicial de Versionamento

- 1º Passo - Instalar o GIT => Software de Versionamento, que faz cópias de versões antigas sempre quando é feito o commit. 
- 2º Passo - Configurar o GIT
    - git config --global user.name "SeuUsername"
    - git config --global user.email "meu@email.com"
- 3º Passo - Iniciar o Repositório dentro do Projeto (.git)
    - git init
- 4° Passo - Sicronizar o GIT com o GITHUB
    - Criar um Repositório no Github
    - git remote add origin "endereço do Repositório" 
- 5° Passo - Adicionar arquivos ao repositório local (GIT)
    - git add . (Adiciona todos os aquivos, se for apenas 1 coloque o nome do arquivo)
- 6° Passo - Criar a versão local 
    - git commit -m "meu texto" indicado colocar a data.
- 7° Passo - Enviar para o Github (nuvem) 
    - git push -u origin main
- 8° Passo - Atualizar repositório local com arquivos da nuvem 
    - git pull 
- 9° Passo - Clonar meu Repositório da nuvem 
    - git clone "endereço do repositório"