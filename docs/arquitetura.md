# Arquitetura de Software (Planejada)

Objetivo: manter o código **confiável, legível e fácil de manter** por duas pessoas com pouca experiência em Java, com apoio de IA.

## Princípio Central: Subsistemas + FSM Simples

Em vez de frameworks *command-based* complexos, o projeto usará:

- **Subsistemas isolados:** cada mecanismo do robô é uma classe Java própria com métodos simples e claros (ex.: `init()`, `update()`, `stop()`, ações diretas).
- **Máquina de Estados (FSM):** usada principalmente no Autônomo e em sequências curtas (ex.: coletar → posicionar → lançar), deixando fácil entender e depurar exatamente em qual passo o robô está.
- **Constantes centralizadas:** valores ajustáveis (PID, limites de servo, potências, offsets de câmera) ficam isolados para facilitar calibração via **FTC Dashboard**.

## Estrutura de Pacotes Sugerida (Java — em inglês)

Quando o projeto Gradle do FTC SDK for criado em janeiro:

```text
org.firstinspires.ftc.teamcode/
├── config/
│   ├── RobotConstants.java       # Constantes gerais e nomes de hardware
│   └── TuningConstants.java      # Ganhos PID e parâmetros ajustáveis no Dashboard
├── subsystems/
│   ├── Drivetrain.java           # Mecanum + Field/Robot-Centric (Marcos)
│   ├── Turret.java               # Rotação e controle PID da torreta (Marcos)
│   ├── Shooter.java              # Lançador integrado à torreta (Marcos)
│   ├── VisionAprilTag.java       # Webcam USB + detecção AprilTags (Marcos)
│   ├── Intake.java               # Coleta (Pedro)
│   └── PollenSweeper.java        # Chapa com servos para retirar pollen das flowers (Pedro)
├── opmodes/
│   ├── teleop/
│   │   └── MainTeleOp.java       # Integração dos 2 pilotos
│   └── auto/
│       ├── RedAuto.java          # Autônomo lado Vermelho
│       └── BlueAuto.java         # Autônomo lado Azul
└── pedro/
    └── ...                       # Configurações/paths do Pedro Pathing
```

> **Por que essa estrutura evita conflitos?**  
> Pedro e Marcos editam arquivos diferentes (`Intake.java` e `PollenSweeper.java` vs. `Drivetrain.java`, `Turret.java`, `VisionAprilTag.java`). Os pontos de encontro são apenas `MainTeleOp.java` e `RobotConstants.java`, que recebem mudanças pequenas e rápidas.

## Como Adicionar um Novo Subsistema

Sempre que um mecanismo novo entrar no robô (ex.: elevador, garra, LED):

1. Criar uma classe própria em `subsystems/<SubsystemName>.java` (nome em inglês).
2. Adicionar as portas/nomes de hardware em `config/RobotConstants.java`.
3. Definir o dono (Marcos ou Pedro) na tabela de [divisao-equipe-e-git.md](divisao-equipe-e-git.md).
4. Integrar no `MainTeleOp.java` usando o controle acordado em [hardware-e-controles.md](hardware-e-controles.md).
5. Seguir o ciclo de 5 etapas do [AGENTS.md](../AGENTS.md) até estar 100% testado antes de subir para a `main`.
