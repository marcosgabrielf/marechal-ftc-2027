# Hardware Previsto e Divisão de Controles

Este documento guarda o que já está definido e será atualizado quando o CAD e o robô físico existirem em janeiro de 2027.

## Hardware Previsto (Atual)

| Item | Status / Observação |
| :--- | :--- |
| Controlador | **1x Control Hub** |
| Chassi | 4 rodas **mecanum** com motores e **encoders integrados** |
| IMU | Integrada no Control Hub (modelo exato a confirmar em janeiro: BHI260AP ou BNO055) |
| Câmera | **Webcam USB comum** (para AprilTags) |
| Intake | Previsto (atuador a definir) |
| Lançador + Torreta | Previsto (atuador, redução e limite de giro a definir) |
| Retirada de *pollen* das *flowers* | Mecanismo com **servos** que abaixam uma chapa |
| Sensores extras | Provavelmente **nenhum** (sem dead wheels e sem OTOS) |

> [!WARNING]
> **Alerta de Portas (1 Control Hub):**  
> Um Control Hub possui apenas **4 portas de motor DC** e **6 portas de servo** (mais USB para webcam). Como o chassi mecanum usa as **4 portas de motor**, não sobram portas de motor para lançador, torreta ou intake.  
> Em janeiro, antes de fechar o projeto mecânico, será necessário decidir entre:
>
> - Adicionar um **Expansion Hub** (+4 portas de motor e +6 de servo), **ou**
> - Acionar mecanismos extras com **servos** (atenção ao limite de 6 servos e à força/velocidade necessária para um lançador).

## Divisão dos 2 Pilotos (TeleOp)

Princípio: **Piloto 1 dirige e posiciona; Piloto 2 opera mecanismos e pontuação**, mantendo a partida estável mesmo se a visão falhar.

### Gamepad 1 — Condução (Driver)

- **Analógico esquerdo:** translação (frente/trás/lateral — mecanum)
- **Analógico direito (eixo X):** rotação do chassi
- **Botão dedicado (ex.: `A` ou `Start`):** alternar entre **Field-Centric** e **Robot-Centric**
- **Botão de reset de giro (ex.: `Y` / `Back`):** zerar orientação da IMU (*reset heading*)
- **Gatilho/botão de precisão (ex.: `LB`):** modo lento (*slow mode*) para alinhamento fino e retirada de *pollen*
- **Ação rápida opcional:** abaixar/subir a chapa de *pollen* (caso seja mais prático para quem dirige perto da *flower*)

### Gamepad 2 — Mecanismos e Torreta (Operator)

- **Gatilho direito / esquerdo (`RT` / `LT`):** ligar/reverter **Intake**
- **Analógico direito (eixo X):** controle **manual** da torreta (sempre disponível como *fallback*)
- **Botão de mira passiva (ex.: segurar `RB`):** ativa assistência de **AprilTag** na torreta enquanto segurado; ao soltar ou se perder a tag, volta imediatamente ao controle manual
- **Botão de lançamento (ex.: `X` ou `A`):** aciona o lançador
- **Botão de *pollen* (ex.: `B`):** abaixa/recolhe a chapa dos servos (pode ser movido para o Gamepad 1 conforme preferência nos treinos)

*(O mapeamento exato dos botões é fácil de trocar nos testes em quadra.)*
