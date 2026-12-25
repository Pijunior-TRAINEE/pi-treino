# pi-treino: seu primeiro Pull Request

Repositório de treino do **Trainee de Projetos da Pi Júnior**. Aqui você pratica o caminho completo de uma entrega antes da primeira que vale: fork, branch, commit, push e Pull Request (PR).

**Sua tarefa:** adicionar um arquivo com a sua apresentação na pasta `participantes/` e enviá-lo por Pull Request. Quando o PR for integrado, a etapa de Git e GitHub do nivelamento está concluída.

Pode errar à vontade: este repositório existe para isso.

## As palavras novas

O **Git** guarda o histórico do seu projeto no computador. O **GitHub** é o site onde esse projeto fica na nuvem e a equipe trabalha junto. Você vai fazer este caminho:

```mermaid
flowchart TB
    O[Repositório oficial<br/>da Pi Júnior] -- 1: fork --> F[Seu fork<br/>no GitHub]
    F -- 2: clone --> P[Pasta no seu<br/>computador]
    P -- 3: branch e commit --> P
    P -- 4: push --> F
    F -- 5: Pull Request --> O
```

| Palavra | O que é |
|---|---|
| Repositório | A pasta do projeto com todo o histórico de mudanças. |
| Fork | A sua cópia do repositório oficial, na sua conta do GitHub. |
| Clone | Baixar essa cópia para o seu computador. |
| Branch | Uma linha de trabalho separada, para não mexer direto na `main`, a linha principal. |
| Commit | Um ponto salvo no histórico, com uma mensagem que diz o que mudou. |
| Push | Enviar os seus commits do computador para o GitHub. |
| Pull Request (PR) | O pedido para a equipe revisar o seu trabalho e juntá-lo ao repositório oficial. |
| Merge | O momento em que o pedido é aceito e o seu trabalho entra no repositório oficial. |

Não precisa decorar: as trilhas de Git e de GitHub explicam cada uma com calma.

## Antes de começar

Você precisa ter:

- o Git configurado com seu nome e e-mail ([guia de Git](https://pijunior-ufmg.github.io/pi-lib/tools/git/));
- uma conta no GitHub com chave SSH ([Conectar ao GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/conexao-HTTPS-vs-SSH/));
- no Windows, o terminal do **Ubuntu** aberto, dentro do WSL.

Confira a chave SSH:

```bash
ssh -T git@github.com
```

A resposta deve começar com `Hi <seu-usuario>!`.

## Passo a passo

Troque `<seu-usuario>` pelo seu nome de usuário do GitHub em todos os comandos.

### 1. Faça o fork e clone

No alto desta página, clique em **Fork** e depois em **Create fork**. Isso cria uma cópia do repositório na sua conta.

![Página de um repositório no GitHub com o botão Fork marcado](imagens/gh-01-fork.png)

![Tela Create a new fork, com a sua conta em Owner e o botão Create fork](imagens/gh-02-criar-fork.png)

Você cai na página do **seu fork**. O endereço SSH dele fica no botão verde **Code**:

![Menu do botão Code, com a aba SSH e o botão de copiar marcados](imagens/gh-03-copiar-ssh.png)

Em seguida, no terminal:

```bash
mkdir -p ~/projetos && cd ~/projetos
git clone git@github.com:<seu-usuario>/pi-treino.git
cd pi-treino
git remote add upstream git@github.com:Pijunior-TRAINEE/pi-treino.git
git remote -v
```

Você deve ver dois apelidos: `origin`, que é o **seu fork**, e `upstream`, que é o **repositório oficial**.

### 2. Crie uma branch

```bash
git pull upstream main
git switch -c feat/treino-<seu-usuario>
```

### 3. Crie o seu arquivo

Copie o modelo e abra o projeto no VS Code:

```bash
cp participantes/_modelo.md participantes/<seu-usuario>.md
code .
```

Preencha `participantes/<seu-usuario>.md` e salve. Não altere o `_modelo.md` nem o arquivo de outra pessoa.

> O repositório é **público**. Não coloque telefone, e-mail, matrícula ou outros dados pessoais.

### 4. Registre e envie

```bash
git status
git add participantes/<seu-usuario>.md
git commit -m "feat(treino): adiciona <seu-usuario>"
git push -u origin feat/treino-<seu-usuario>
```

### 5. Abra o Pull Request

1. Abra o seu fork no GitHub e clique em **Compare & pull request**.

   ![Aviso amarelo do GitHub com o botão Compare and pull request](imagens/gh-12-compare-pull-request.png)

2. Confira os dois lados:
   - **base repository:** `Pijunior-TRAINEE/pi-treino`, branch `main`;
   - **head repository:** `<seu-usuario>/pi-treino`, branch `feat/treino-<seu-usuario>`.

   ![Tela de abertura do PR: base, para onde vai, e head, de onde vem](imagens/gh-13-base-e-origem.png)

3. Use o título `feat(treino): adiciona <seu-usuario>`.
4. Preencha a lista de conferência e clique em **Create pull request**.

### 6. Responda à revisão

Alguém da equipe vai comentar ou aprovar. **Enquanto espera,** adiante as etapas 7 (Python) e 8 (Docker) do [nivelamento](https://github.com/Pijunior-TRAINEE#nivelamento-inicial): elas não dependem deste PR.

Se pedirem um ajuste, edite o arquivo **na mesma branch** e envie de novo. O PR é atualizado sozinho:

```bash
git add participantes/<seu-usuario>.md
git commit -m "fix(treino): ajusta apresentação"
git push
```

### 7. Atualize o seu computador

Depois que o PR for integrado:

```bash
git switch main
git pull upstream main
git push origin main
git branch -d feat/treino-<seu-usuario>
```

## Pronto quando

- [ ] O seu PR aparece como **Merged**.
- [ ] O seu arquivo está na pasta `participantes/` do repositório oficial.
- [ ] A sua `main` local está atualizada e a branch do treino foi apagada.

**Próximo passo:** volte ao [nivelamento inicial](https://github.com/Pijunior-TRAINEE#nivelamento-inicial) e siga para Python com `uv`. Depois, comece a primeira trilha da [jornada](https://github.com/Pijunior-TRAINEE#nossa-jornada). Nas trilhas, o fluxo é o mesmo; só mudam a pasta e o nome da branch.

## Se algo der errado

| O que aconteceu | O que fazer |
|---|---|
| `Permission denied (publickey)` | O GitHub não reconheceu sua chave SSH. Siga [Conectar ao GitHub](https://pijunior-ufmg.github.io/pi-lib/tools/conexao-HTTPS-vs-SSH/#permission-denied-publickey). No Windows, a chave precisa ser criada dentro do Ubuntu. |
| `Permission to Pijunior-TRAINEE/pi-treino.git denied` | Você clonou o repositório oficial, e não o seu fork. Corrija com `git remote set-url origin git@github.com:<seu-usuario>/pi-treino.git`. |
| O Git pede usuário e senha | O clone foi feito por HTTPS. Use o mesmo comando da linha acima. |
| Fiz o commit na `main` | Rode `git switch -c feat/treino-<seu-usuario>` e envie essa branch. O commit vai junto. |
| O PR mostra arquivos que não são meus | Confira se a branch saiu da `main` atualizada e peça ajuda no próprio PR. |

Travou em outro ponto? Anote o comando e a mensagem de erro, e siga a [escada de ajuda](https://github.com/Pijunior-TRAINEE#como-lidar-com-um-problema).

> **Sobre as imagens:** adaptadas da [documentação do GitHub](https://docs.github.com/pt), © GitHub, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), com marcações nossas; a tela de criação do fork é uma captura do próprio site.

---

## Para quem revisa

- Confira se o PR altera **um único arquivo**, com o nome de usuário da pessoa, e se não há dados pessoais.
- Deixe pelo menos um comentário, para que todos passem por uma revisão.
- Integre com **Create a merge commit**. Com *squash*, o `git branch -d` do passo 7 é recusado.
- PR integrado significa etapa de Git e GitHub concluída.
