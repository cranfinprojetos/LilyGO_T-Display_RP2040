# LilyGO T-Display RP2040

Material de estudo e configuração da placa **LilyGO T-Display RP2040** (RP2040 com display TFT integrado): firmware, biblioteca gráfica, código de exemplo e tutorial passo a passo em português e inglês para deixar a placa funcionando na Arduino IDE.

## Conteúdo do repositório

- `Tutorial em português.txt` / `Tutorial em Inglês.txt` — passo a passo de instalação
- `firmware/` — firmware `.UF2` da placa
- `TFT_eSPI/` — biblioteca gráfica do display
- `LILYGO-T-display-RP2040-main/` — material original da LilyGO
- `LilyGO_T-Display_RP2040/` — código de exemplo
- `Imagem 1.png` — imagem de referência dos botões e do pacote da placa

## Como configurar (resumo do tutorial)

1. Baixe o material original em https://github.com/Xinyuan-LilyGO/LILYGO-T-display-RP2040 e descompacte.
2. Com a placa conectada ao computador e a Arduino IDE aberta, entre em modo de gravação: segure o botão **BOOT**, aperte o **RESET** por 1–2 s e solte, depois solte o BOOT. A placa aparece como dispositivo USB (`RPI-RP2`).
3. Arraste o arquivo `.UF2` da pasta `firmware` para esse dispositivo USB. Ao fechar, a animação aparece na tela.
4. Adicione a biblioteca do display manualmente na Arduino IDE (pasta incluída neste repositório).
5. Adicione o suporte à placa RP2040 usando a URL de pacotes do arduino-pico: https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json — instale o pacote indicado na `Imagem 1.png` (outro pacote não funciona).
6. Selecione a placa e a porta corretas na IDE e envie o código de exemplo para testar.

## Autor

Davi Vieira da Silva (Cranfin) — Licenciatura em Computação, IFBA Santo Amaro · Equipe EngreBot · GIRAI/CompSamaro
