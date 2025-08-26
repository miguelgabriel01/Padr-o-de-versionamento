# Padrões de GIT - Guia Rápido </>

![CyWHQxlUoAA79pS](https://github.com/user-attachments/assets/7f70e3e0-4baa-4b99-8dfc-3640e79be54f)


criado por Miguel Gabriel
 
- Nomeando Branch
- Padrão - Desenvolvimento
- Projetos
- Build fix 
- Commit Messages
- Geral
- Refactor
- Comandos uteis do Git:
- Atualizando a sua branch com a Master
- Para mudar o nome da branch
- Para adequar commits 
- Operações de Merge Local
- Fluxo de Resolução de Conflito

## Nomeando Branch

### Padrão - Desenvolvimento
Os padrões de Branch devem seguir o seguinte formato:

```
prefixo + / + ID da task no jira
```

O Prefixo sendo :

- task           →  Nova adição individual
- story         →  Historia no Jira(ou outra plataforma)
- epic           →  Épico no Jira(ou outra plataforma)
- bug           →  Solução de algo que está acontecendo em Dev/Hml/Prd

Exemplo
 - task/MGBS-123

** Prefixo sempre em letra minúscula **



### Projetos
No caso de um projeto novo colocar sempre no seguinte padrão:
```
project + / + nome-do-projeto
```

Esse tipo de Branch ocorre quando algum time está trabalhando em projeto apartado que eventualmente vem a ser introduzido no repositório maior pra unificação de códigos.

Exemplo
  - project/novo-modelo-banking

** Prefixo sempre em letra minúscula **

### Build fix 
No caso, de ao executar um merge de um Pull Request na develop e, esse Pull Request ocasionar uma falha no step do Build. Solicitamos aos desenvolvedores que crie uma branch para resolver o problema do build. A branch deve ser criada baseada na develop(geralmente a main só recebe os codigos pós envio de projeto para produção), apenas nestes casos de resolução de problemas de build. A nomenclatura da branch deve seguir o seguinte padrão:

```
build-fix + / + data corrente
```

Exemplo:

```
build-fix/02-02-2024
```

## Commit Messages

### Geral
Commit messages devem, em geral, seguir o seguinte padrão:

```
<issue_id que esta indicado no nome da branch> <verbo> <Resumo do commit>
<Outros Issues Id>
<linha em branco>
<Explicar qual é o contexto (problema que está ocorrendo ~ se houver)>
<Explicar a solução proposta pelo commit (o que o commit faz)>
```

Os verbos sendo

- **feat** → adiciona uma nova funcionalidade (ex.: novo endpoint, botão, módulo).  
- **fix** → corrige um erro ou bug no código.  
- **docs** → mudanças em documentação (README, comentários, Wiki).  
- **style** → mudanças visuais ou de formatação, que não afetam a lógica (espaços, indentação, ponto e vírgula).  
- **refactor** → reestruturação do código sem mudar comportamento (melhoria de legibilidade, organização).  
- **test** → criação ou alteração de testes automatizados.  
- **chore** → tarefas de manutenção que não impactam a aplicação (configs, dependências, build).  
- **perf** → alterações para melhorar performance.  
- **ci** → mudanças em pipelines, integração contínua (GitHub Actions, Jenkins, etc.).  
- **build** → alterações que afetam o processo de build ou dependências.  
- **revert** → quando você desfaz um commit anterior.  

### Resumo dos mais comuns no dia a dia
`feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`



Ex na branch task/MGBS-157: 

```
MGBS-157 com adição do método GET no fluxo de busca de usuários
O fluxo de busca de usuários não tinha uma maneira de recuperar usuários com itens pendentes.
Novo método GET adicionado ao fluxo de busca de usuários para listar usuários com status pendente no mês atual.
```

Ex na branch task/MGBS-155 com outras atividades que estão relacionados: 

```
MGBS-155 feat add GET method in user search flow
MGBS-125, MGBS-140
User search flow needed a new method to retrieve users with pending status
New GET method added in user search flow that allows listing users with pending status in the current month
```

Lembrando que tudo deve ser feito em inglês(Opicional)

Para fazer o commit como no formato acima o comando pode ser dado da seguinte forma:
```bash
git commit -m "<issue_id> <verbo> <Descrever o que o commit faz>" -m "<Outras atvs relacionadas(se tiver)> " -m " " -m "<Explicar qual é o contexto (problema que está ocorrendo se houver)>" -m "<Explicar a solução proposta pelo commit (o que o commit faz)>"
```

### Refactor
Só pode ser usado em caso de alterações que não mexem com a lógica em si ( remover linhas brancas / mover funções de linha / identação / removendo comentários antigos … )

Nesse caso o commit fica:
```
<issue_id> [ref] <Resumo do commit>
```

Nota-se que a parte de <verbo> dele é [ref] com os colchetes, isso serve para identificarmos essas mudanças mais facilmente no histórico e validarmos que realmente não quebrou nada

Ex:
```
MGBS-142 [ref] removed white lines
```

Para fazer o commit como no formato acima o comando pode ser dado da seguinte forma:
```bash
git commit -m "<issue_id> [ref] <Descrever o que o commit faz>"
```

## Comandos uteis do Git:
### Atualizando a sua branch com a Master
```bash
git merge -i origin/master
```

Confirmar commits

Resolver conflitos se houver ( Chamar um companheiro caso haja dúvidas )

```bash
git push origin <nomeDaSuaBranch>
```

Obs.: Não orientamos utilizar rebase no fluxo atual, pois ele reescreve o histórico.
Um bom artigo para entender como o rebase funciona é o seguinte: ["Git Merge e Git Rebase: quando usá-los?"](https://www.treinaweb.com.br/blog/git-merge-e-git-rebase-quando-usa-los) 

### Rebase (Git) - Resumo

**O que é:**  
Comando que **reescreve o histórico de commits**, colocando suas alterações “em cima” de outro branch.

**O que faz:**

* Atualiza sua branch com commits de outro branch
* Deixa o histórico linear
* Altera os IDs dos commits antigos

**Por que não usar no fluxo atual:**

* Reescreve o histórico
* Pode gerar conflitos se a branch for compartilhada
* Para fluxos colaborativos, prefira `merge` que mantém o histórico intacto

### Para mudar o nome da branch
```bash
git branch -m <novo nome da branch> 
```

### Para adequar commits 
```bash
git commit --amend -m "<ID> <verbo> <commit>" -m " " -m "descrição" 
```
Muda o nome do último commit pra deixar já com o novo padrão

Para verificar se a mensagem está ok pode ser dado um tig ou caso não funcione um git log

Alternativamente, um git log mais fácil de verificar as informações, onde a parte branca mostra a commit message, pose se mandar o seguinte comando:
```bash
git log --pretty=format:'%C(blue)%h%C(yellow)%d %C(white)%s - %C(cyan)%cn, %C(yellow)%cr'
```

Para subir isso no repositório após ter mudado a mensagem
```bash
git push origin <nomeDaSuaBranch> -f
```

```bash
git rebase -i origin/master
# ou
git rebase -i HEAD~X   →  Alteração de commits em geral. 
```
No segundo ponto o X é o número até onde quer os commits para alterar a mensagem.
Um bom tutorial que explica alteração de commit messages:
https://linuxize.com/post/change-git-commit-message/  (em inglês)

Para verificar se a mensagem está ok pode ser dado um tig ou caso não funcione um git log

Alternativamente, um git log mais fácil de verificar as informações, onde a parte branca mostra a commit message, pose se mandar o seguinte comando:
```bash
git log --pretty=format:'%C(blue)%h%C(yellow)%d %C(white)%s - %C(cyan)%cn, %C(yellow)%cr'
```

Para subir isso no repositório após ter mudado a mensagem se da um:
```bash
git push origin <nomeDaSuaBranch> -f
```

Tópicos externos que também impedem o merge de um commit:

- Caso o PR não tenha approve de nenhum outro desenvolvedor ou tech lead de squad diferente da dele.

## Operações de Merge Local
Existe o caso de um item precisar de uma resolução de conflito, quando isso acontecer precisa ser feito um merge local p/ resolução.

## Fluxo de Resolução de Conflito
Criar uma Branch Auxiliar para Resolução de Conflitos:

Crie uma nova branch a partir da develop / branch-destino para servir como auxiliar na resolução dos conflitos. Nomeie-a seguindo o padrão<type>/<jira_id>-conflict-<destination_branch> -> story/STFC-333-conflict-dev .

```bash
git checkout develop
git pull origin develop
git checkout -b story/MGBS-333-conflict-dev
```

Fazer o Merge da Branch de Trabalho com a Branch Auxiliar:

Faça o merge da sua branch de trabalho na branch auxiliar para identificar os conflitos.

```bash
git merge origin/story/[sua-branch]
```

Resolver os Conflitos:

Resolva todos os conflitos localmente. Utilize sua IDE ou editor de texto favorito para resolver os conflitos nos arquivos modificados. Após resolver os conflitos, adicione os arquivos modificados e finalize o merge.

```bash
git add .
git commit -m "Resolve conflicts between story/[sua-branch] and develop"
git push
```

Atualizar o Pull Request:

Abrir um Novo PR: - Crie um novo PR a partir da branch story/MGBS-333-conflict-dev para a branch develop. - Inclua uma descrição clara sobre a resolução de conflitos e faça referência ao PR original, se necessário (colocar o link do PR antigo, com conflito).

O antigo PR, você pode editar apontando para a branch candidate ou declinar ele colocando o link do Novo PR

O QUE NÃO FAZER:

1) Atualizar a branch com a develop - Nunca atualize sua branch de trabalho com a branch develop. Caso seja necessario busque um RM para que se encontre uma solução.

2) Nunca utilize o REBASE para atualizar sua branch de trabalho.
