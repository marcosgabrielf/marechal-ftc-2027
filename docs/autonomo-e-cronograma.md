# Estratégia de Autônomo e Cronograma Macro

## 1. Estratégia de Autônomo (Foco em Confiabilidade)

Objetivo definido: **funcionar em ambos os lados (Vermelho e Azul)** e **pontuar o máximo de forma confiável**, mesmo que a rotina seja simples.

Princípios:

- **Priorizar consistência:** é melhor pontuar menos e acertar **9/10 vezes** do que tentar uma rotina agressiva que falha metade das partidas.
- **Mesma lógica, espelhada:** criar uma base única de rotina e parametrizar/espelhar as coordenadas para `RedAuto` e `BlueAuto`.
- **FSM com *timeouts*:** cada etapa (mover, buscar tag, alinhar, lançar, recolher) tem um tempo máximo de segurança — se algo travar, o robô avança para a próxima etapa ou encerra com segurança.
- **Correção visual pontual:** aproveitar AprilTags visíveis da arena para re-alinhar a posição `(X, Y)` antes de ações críticas, compensando o *drift* das rodas mecanum.
- **Versão 1 (segura) antes da Versão 2:** primeiro fechar um autônomo simples e 100% repetível; só depois adicionar ciclos extras.

## 2. Cronograma Macro (Jan → Mar/2027)

Janela aproximada de **8 semanas** entre meados de janeiro e a viagem (~16 de março de 2027).

| Período | Foco Principal |
| :--- | :--- |
| **Meados–Fim de Jan** | Fechar hardware (incluindo definição de portas do Control Hub), criar projeto Gradle do FTC SDK com Pedro Pathing + Dashboard, e começar subsistemas básicos |
| **Início de Fev** | Chassi mecanum rodando (Field/Robot-Centric), Intake e mecanismo de *pollen* prontos; primeiros testes de calibração de encoders + IMU |
| **Meio de Fev** | Pedro Pathing calibrado, AprilTags lendo de forma estável, torreta + lançador funcionando (manual + mira passiva) |
| **Fim de Fev** | Autônomo V1 confiável em ambos os lados (Vermelho e Azul) + integração completa dos 2 pilotos no TeleOp |
| **Início de Mar** | Repetibilidade, ajuste fino de PID, correções de campo e **congelamento de código estável** |
| **~18 de Mar** | Viagem para Salvador (BA) — Nacional FTC 2026–2027 |
