# LinTrucks VTC 0.1.0-31 — Linux

Traz temas para o app e para o overlay, com página inicial e configurações novas.

## O que mudou

- **Temas do app:** Ametista (padrão), Gaturamo, Céu, Noite, Mata e Claro, com cor de destaque à escolha. Ficam em **Configurações > Aparência**.
- **Overlay do seu jeito:** tema, quatro formatos (barra, blocos, compacta e coluna), cores, transparência e cantos, com prévia na hora.
- **Altura do overlay:** acompanha o tamanho da fonte, de 9 a 28, ou fica fixa no valor que você escolher.
- **Campos que não cabem:** passam para a linha de baixo em vez de sumir.
- **Página inicial:** velocímetro grande, viagem, combustível e conexões quando o jogo está aberto.
- **Segurança:** saiu a biblioteca `zbus`, que tinha avisos de segurança. Ela vinha com o suporte a leitor de tela, que não existe mais no app.
- **Seus dados continuam:** histórico, perfil e configurações são reaproveitados.

## Limites conhecidos

- Uma viagem completa com esta versão ainda não foi testada.
- O ATS, o ETS2 nativo para Linux e a instalação no Fedora ainda não foram testados com esta versão.
- `chrono`, `paste` e `ttf-parser` estão sem manutenção pelos autores.

## Plugin de telemetria

É o mesmo da 0.1.0-30, carregado sem falha pelo ETS2 no Proton.

## Windows

Não há mudança no Windows nesta publicação. O instalador incluído continua sendo o 0.1.0-28.

## Instalação

Feche o jogo e o cliente antes de atualizar. Use o AppImage, o `.deb` (Debian 12+/Ubuntu 22.04+) ou o `.rpm` (Fedora 45) e confira o `SHA256SUMS.txt`. Os fontes do VTC continuam privados. Os avisos e fontes de terceiros, incluindo as alterações do plugin (LGPL), estão em `Licencas-e-Fontes-Terceiros-0.1.0-31.zip`.
