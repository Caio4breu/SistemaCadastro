# SistemaCadastro

Projeto Java desenvolvido para a atividade prática de Controle de Versão e Gerenciamento de Mudanças com Git (SENAI FATESG).

## Objetivo

Aplicar os conceitos de controle de versão estudados em aula, utilizando Git e GitHub para simular a evolução de um pequeno sistema de software, incluindo criação de branch, commits, merge e versionamento com tags.

## Funcionalidades do menu

```
[---- Sistema de Cadastro ----]
[--------- 1 Cadastrar usuário]
[----------- 2 Listar usuários]
[----------- 3 Excluir usuário]
[-----------------------------]
[---------------------- 0 Sair]
```

## Fluxo de desenvolvimento

- Criação da versão inicial do sistema na branch `main`.
- Criação da branch `feature/cadastro` para desenvolvimento da opção de exclusão de usuário.
- Merge da branch `feature/cadastro` na `main`.
- Criação da tag `v1.1.0` para identificar a versão com a nova funcionalidade.

## Análise rápida

1. Qual a finalidade de uma branch?  
Branches funcionam como ramificações de um projeto, esses "galhos" podem ser usados para desenvolver novas funcionalidades, correções de erros e testes para serem implementados com segurança ao projeto.

2. Qual a diferença entre commit e merge?  
Commits são registros de alterações realizadas no projeto que incluem arquivos modificado, descrições uteis sobre a alteração e a data desa mudança.  

Merge ocorre quando se integra as alterações realizadas em diferentes branches, o processo permite combinar alterações realizadas por pessoas diferentes.

3. Por que é importante utilizar mensagens claras nos commits?
Descrições adequadas nos commits ajudam o projeto a permanecer organizado enquanto facilita a comunicação entre os membros da equipe. Isso garante o uso adequado das branches e colabora com a rastreabilidade do projeto.

4. Por que o controle de versão é importante em equipes de desenvolvimento?
Permite que vários desenvlvedores trabalhem no mesmo projeto sem sobrescrever o trabalho do outro e ao mesmo tempo o controle de versão mantém um histórico e todas as alterações, permitindo reverter mudanças problemáticas e facilita a integração de funcionalidades diferentes sendo desenvolvidas paralelamente.

5. O que representa a versão 1.1.0 no contexto desta atividade?
Representa a evolução do sistema depois da inclusão de da possibilidade de exclusão de usuário. O número indica que houve um incremento de funcionalidade (o segundo dígito) em relação à versão inicial (1.0.0), sem quebrar compatibilidade com o que já existia.

6. A tag foi criada direto na interface do GitHub, essa tag também pode ser realizada pela interface CLI, escreva abaixo os comandos git para criação desta tag.
git tag -a v1.1.0 -m "chore(cadastro): versão 1.1.0 com opção de exclusão de usuário"
git push origin v1.1.0