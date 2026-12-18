# SkyNERD #39590 — FTC 2026–2027 (Nacional Salvador)

Documentação base do software do robô da equipe **SkyNERD #39590** para a etapa nacional do FTC 2026–2027, em Salvador (BA).

> **Fase atual:** planejamento e documentação (sem CAD, robô físico ou código Java real ainda).  
> **Início da engenharia/programação:** meados de janeiro de 2027.  
> **Viagem para Salvador:** ~18 de março de 2027.

## Stack Planejada

- **Linguagem:** Java (nomes de código em **inglês**; documentação, comentários e commits em **pt-BR**)
- **SDK:** FTC SDK oficial
- **Trajetória / Odometria:** Pedro Pathing + encoders integrados (4 motores) + IMU + re-localização por AprilTags
- **Visão:** Webcam USB comum + AprilTags (mira opcional/passiva e correção de posição)
- **Controle:** PID + FTC Dashboard (para ajuste fino rápido sem recompilar)
- **Arquitetura:** Subsistemas + Máquina de Estados (FSM) simples, sem frameworks complexos

## Documentação Modular

| Arquivo | Conteúdo |
| :--- | :--- |
| [AGENTS.md](AGENTS.md) | Regras obrigatórias para agentes de IA (Antigravity / Codex) |
| [docs/arquitetura.md](docs/arquitetura.md) | Padrão de código, organização de pastas e como adicionar novos subsistemas |
| [docs/hardware-e-controles.md](docs/hardware-e-controles.md) | Hardware previsto, **alerta de portas do Control Hub** e divisão dos 2 pilotos |
| [docs/odometria-e-visao.md](docs/odometria-e-visao.md) | Estratégia mecanum sem dead wheels, Pedro Pathing, AprilTags, torreta e PID |
| [docs/divisao-equipe-e-git.md](docs/divisao-equipe-e-git.md) | Divisão Marcos vs. Pedro, trabalho paralelo sem conflitos e recomendação de IDE |
| [docs/autonomo-e-cronograma.md](docs/autonomo-e-cronograma.md) | Estratégia de autônomo confiável (ambos os lados) e marcos até 16/03/2027 |

## Alerta Técnico Prioritário

O planejamento atual prevê **1 Control Hub**, que possui apenas **4 portas de motor** e **6 portas de servo**. Como o chassi mecanum já ocupa as 4 portas de motor, será necessário definir antes da montagem se o lançador/torreta/intake usarão servos ou se será adicionado um Expansion Hub. Veja detalhes em [docs/hardware-e-controles.md](docs/hardware-e-controles.md).
