# Divisão da Equipe, Git e Ferramentas

## 1. Divisão de Responsabilidades (Atual)

A divisão mantém o trabalho paralelo simples e reduz risco de conflitos:

| Frente | Responsável | Arquivos principais |
| :--- | :--- | :--- |
| Chassi mecanum + Field/Robot-Centric | **Marcos** | `subsystems/Drivetrain.java` |
| Odometria + Pedro Pathing + Autônomo | **Marcos** | `pedro/`, `opmodes/auto/` |
| AprilTags + Torreta + Lançador + PID | **Marcos** | `subsystems/VisionAprilTag.java`, `Turret.java`, `Shooter.java`, `TuningConstants.java` |
| Integração final e merges na `main` | **Marcos** | `MainTeleOp.java`, PRs no GitHub |
| Intake | **Pedro** | `subsystems/Intake.java` |
| Chapa com servos (*pollen* / *flowers*) | **Pedro** | `subsystems/PollenSweeper.java` |
| Telemetria e ajustes simples de botões/velocidade | **Pedro** | conforme tarefa combinada |

*(Quando novos subsistemas surgirem, basta adicioná-los nesta tabela e em [arquitetura.md](arquitetura.md).)*

## 2. Como Evitar Conflitos no GitHub (Sem Dor de Cabeça)

Os dois programadores deixam a IA conduzir os comandos de Git seguindo o [AGENTS.md](../AGENTS.md):

1. **A `main` só recebe código 100% testado no robô.**
2. **Cada tarefa nasce em sua própria branch** (ex.: `feat/pedro/intake`, `feat/marcos/turret-pid`).
3. **Um dono por arquivo:** enquanto Marcos mexe em `Drivetrain`/`Turret`/visão, Pedro mexe em `Intake`/`PollenSweeper`.
4. **Ciclo curto:** terminou e validou 100% no robô → commit → push → Pull Request para `main` (Marcos revisa e faz o merge).
5. Antes de começar nova tarefa, a IA puxa a `main` atualizada para evitar divergências grandes.

> **Recomendação no GitHub:** ativar proteção simples na branch `main` (exigir Pull Request antes de mesclar) para impedir pushes acidentais.

## 3. Recomendação de IDE: Android Studio (Gradle) vs. OnBot Java

No projeto antigo vocês usaram OnBot Java + Antigravity + Codex. Para este novo robô:

- **Recomendação: projeto oficial FTC SDK (Gradle) no repositório Git**, compilado pelo **Android Studio** (ou Gradle via terminal) e editado com **Antigravity IDE / Codex**.
- **Por quê:** o **OnBot Java não funciona bem** com bibliotecas externas como **Pedro Pathing** e **FTC Dashboard**, além de dificultar muito o controle de versão com **Git/GitHub** para duas pessoas ao mesmo tempo.
- O fluxo continua intuitivo: vocês conversam com a IA no Antigravity/Codex para editar e testar, e usam o botão de *Run/Build* (Android Studio ou comando pronto) para enviar ao Control Hub.
