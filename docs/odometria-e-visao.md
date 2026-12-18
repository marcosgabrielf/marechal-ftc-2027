# Odometria, Pedro Pathing, AprilTags e Torreta

Este documento resume a estratégia realista considerando que **não teremos dead wheels nem OTOS**.

## 1. O Desafio do Mecanum sem Dead Wheels

Em *tank drive*, os encoders integrados dos motores costumam funcionar bem. Já em **rodas mecanum**, os roletes laterais patinam com facilidade (especialmente em *strafe* lateral, aceleração brusca e colisões), gerando **erro acumulado (drift)** na posição estimada `(X, Y)`.

### Estratégia Escolhida (Custo Zero de Hardware)

1. **Base:** Localizador por **encoders integrados dos 4 motores** (`DriveEncoderLocalizer` do Pedro Pathing) combinado com a **IMU** do Control Hub para o ângulo (`heading`) mais confiável.
2. **Mitigação de *drift* no código:**
   - Usar acelerações e velocidades máximas **moderadas** no autônomo (menos patinagem).
   - Evitar trajetórias longas de *strafe* contínuo sem referência visual.
   - Fazer **re-localização por AprilTags** em pontos estratégicos (quando o robô enxerga uma tag conhecida parado/em baixa velocidade, atualiza a pose `(X, Y)` para zerar o erro acumulado).
3. **Compensa fazer re-localização por AprilTag?**  
   **Sim.** Sem dead wheels, ela é a única forma gratuita de corrigir o erro lateral das rodas mecanum durante o autônomo. Deve ser feita apenas quando a tag estiver estável e dentro de uma distância/ângulo confiável (evitar atualizar com leituras ruins ou borradas).

## 2. Pedro Pathing

- Usar **Pedro Pathing** para trajetórias suaves no autônomo e controle de posição.
- Calibrar os multiplicadores de avanço e lateral com cuidado no piso real da arena (ou similar) antes de gravar múltiplos caminhos.
- Manter os caminhos curtos e modulares para facilitar testes e ajustes lá em Salvador.

## 3. AprilTags + Torreta (Mira Opcional e Passiva)

Para garantir que a visão **nunca estrague uma partida**:

- A mira automática é **passiva e opcional**: só atua quando o piloto **ativa explicitamente** (ex.: segurando um botão) ou em um passo específico do autônomo com *timeout*.
- **Fallback manual imediato:** se a webcam não enxergar a tag, a leitura cair ou demorar, o piloto continua girando a torreta normalmente no analógico.
- **Fase 1 (prioridade — confiável):** alinhar a torreta com o robô **parado ou em baixa velocidade**, usando PID simples para zerar o erro angular até o alvo.
- *Shoot-on-the-move* (compensar movimento do robô enquanto atira) fica fora do escopo inicial — só considerar se o básico já estiver 100% estável.

## 4. PID e FTC Dashboard

- **Sim, vale usar FTC Dashboard:** permite ajustar os ganhos de PID (torreta, lançador se aplicável, e Pedro Pathing) ao vivo pelo navegador, **sem precisar recompilar e reenviar código** a cada tentativa. Isso economiza muito tempo entre janeiro e março.
- Deixar os valores de PID separados em `TuningConstants.java` e, depois de estabilizados, fixar os valores finais no código.
