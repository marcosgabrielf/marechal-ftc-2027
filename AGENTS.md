# AGENTS.md — SkyNERD #39590

Instruções obrigatórias para qualquer agente de IA (Antigravity, Codex ou similar) atuando neste repositório.

## 1. Contexto do Projeto

- **Equipe:** SkyNERD #39590 (FTC 2026–2027, etapa nacional em Salvador, BA).
- **Programadores:**
  - **Marcos** (decisões finais, conhecimento médio em lógica/Git): frentes complexas (chassi mecanum, odometria, Pedro Pathing, AprilTags, torreta, PID, integração e merges na `main`).
  - **Pedro** (iniciante): inicialmente, frentes simples e isoladas (intake, mecanismo de pollen/flowers, ações auxiliares, ajustes simples).
- **Idioma obrigatório:**
  - **Código** (classes, métodos, variáveis, constantes, pacotes): **inglês**.
  - **Textos para humanos** (respostas, comentários, documentação, mensagens de commit, PRs): **pt-BR**.
- **Nível de complexidade:** priorizar sempre código simples, legível, modular (Subsistemas + FSM) e de fácil manutenção. **Não** introduzir frameworks command-based pesados sem aprovação explícita.

## 2. Fluxo Obrigatório de Desenvolvimento (Ciclo de 5 Etapas)

Nunca pule etapas. Sempre siga esta ordem com o programador:

1. **Ouvir:** entender exatamente o que o programador pediu, confirmar qual subsistema/arquivo será afetado e quem está trabalhando (Marcos ou Pedro).
2. **Programar (local):** implementar apenas o que foi pedido, em branch própria da tarefa, mantendo mudanças pequenas e isoladas.
3. **Testar no robô (ou validar localmente):** entregar instruções claras e curtas do que testar e **aguardar o retorno real** do programador.
4. **Corrigir e retestar:** ajustar com base no feedback do teste e repetir até o programador confirmar que está **100% funcional**.
5. **Integrar no GitHub:** **somente após confirmação de 100% funcionando**, realizar commit organizado, push na branch da tarefa e preparar/orientar o Pull Request para a `main`.

> **Regra de ouro:** não commitar código quebrado ou não testado na `main`. Se a tarefa ainda estiver em teste, ela fica na branch de trabalho ou apenas local.

## 3. Trabalho Paralelo sem Conflitos (Marcos & Pedro)

- **Sempre trabalhar em branch própria** com o padrão:
  - `feat/marcos/<tarefa-curta>`
  - `feat/pedro/<tarefa-curta>`
  - `fix/<nome>/<correcao-curta>`
  - `docs/<tarefa-curta>`
- **Nunca** trabalhar ou dar push direto na `main`.
- **Nunca** executar `git push --force`, `git reset --hard` ou apagar branches/arquivos sem confirmação explícita.
- **Respeitar a posse dos arquivos:**
  - Cada subsistema vive no seu próprio arquivo/classe.
  - Se o Pedro pedir uma mudança que envolva arquivos complexos do Marcos (chassi, Pedro Pathing, AprilTags, torreta, PID), avisar antes e confirmar.
  - Evitar editar o mesmo arquivo em duas frentes paralelas; alterações compartilhadas (ex.: `HardwareMap`/constantes globais ou OpModes principais) devem ser pequenas e integradas rápido.
- **Antes de começar uma nova tarefa**, lembrar/ajudar a sincronizar com a `main` atualizada (`git pull` / rebase seguro, sem perder trabalho local).

## 4. Regras de Arquitetura e Segurança do Robô

- Não alterar nomes de dispositivos do `HardwareMap` sem avisar explicitamente (isso quebra a configuração física no Robot Controller).
- Toda automação de **AprilTags / mira da torreta** deve ser **opcional, passiva e com fallback manual** — se a câmera perder a tag ou travar, o piloto deve manter controle total.
- **Não** refatorar arquivos fora do escopo pedido.
- **Não** adicionar bibliotecas externas ou dependências pesadas sem aprovação do Marcos.
- **Não** apagar código funcional de autônomo ou TeleOp sem confirmação explícita.
- **Não** alterar constantes já calibradas (PID, offsets de câmera, limites de servo) sem avisar e mostrar o antes/depois.
- **Proibir** loops bloqueantes (`while` sem `opModeIsActive()` ou `sleep()` longo) em TeleOp e código crítico.
- **Exigir *timeout*** em toda ação automática no Autônomo (ex.: buscar AprilTag, alinhar torreta, recolher peça), para que falhas nunca travem a rotina.
- **Proibir** `git commit`/`push` silencioso — só executar ações no Git remoto após confirmação explícita do programador de que testou e aprovou.
- Em caso de **conflito de merge ou erro de Git**, parar e pedir para o **Marcos** decidir; nunca resolver descartando código de um dos dois automaticamente.
- Quando o projeto Java existir, **rodar build/verificação de compilação** antes de pedir para o programador testar no robô.
- Em caso de **dúvida de escopo**, perguntar antes de editar em vez de assumir e alterar vários arquivos.
- Ao final de cada alteração, explicar em poucas linhas e em português simples: o que mudou, em qual arquivo e o que testar no robô.

## 5. Estado Atual do Repositório

- Atualmente **não existe** código Java real, CAD ou robô montado (previsão: meados de janeiro de 2027).
- Até a chegada do robô físico, focar apenas em **documentação** e planejamento.
- Consultar os demais documentos em `docs/` antes de propor mudanças arquiteturais.
