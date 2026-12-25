# LinTrucks VTC 0.1.0-30 — Linux

Atualiza bibliotecas internas que tinham avisos de segurança. As funções e o visual são os mesmos da 0.1.0-29.

## O que mudou

- **Bibliotecas atualizadas:** `serde_json` 1.0.157, `url` 2.5.9 e `rusqlite` 0.41.1, que traz o SQLite 3.54.1.
- **Seus dados continuam:** o banco criado pela 0.1.0-29 é reaproveitado, sem conversão manual.

## Se você ainda usa a 0.1.0-28 ou anterior

Esta versão inclui as correções da [0.1.0-29](https://github.com/eritongrnascimento-svg/LinTrucks-VTC/releases/tag/v0.1.0-29): viagens classificadas como Arcade por engano quando o jogo está em outro disco, classe antiga em viagem nova, cargas sem registro completo, visual novo e a aba **Sobre**.

## Limites conhecidos

- Uma viagem completa com esta versão ainda não foi testada. O ATS e o ETS2 nativo para Linux também não.
- `quick-xml` 0.30 continua com avisos de segurança, mas só é usado durante a compilação. `chrono`, `paste`, `ttf-parser`, `zbus_names` e `zvariant` estão sem manutenção pelos autores. A troca depende de atualizar a biblioteca da interface.

## Plugin de telemetria

É o mesmo da 0.1.0-28 e da 0.1.0-29, carregado sem falha pelo **ETS2 1.62.4.2** (jogo pelo Proton).

## Windows

Não há mudança no Windows. O instalador incluído continua sendo o 0.1.0-28 e não recebeu estas atualizações de bibliotecas.

## Instalação

Feche o jogo e o cliente antes de atualizar. Use o AppImage, o `.deb` (Debian 12+/Ubuntu 22.04+) ou o `.rpm` (Fedora 45) e confira o `SHA256SUMS.txt`. Os fontes do VTC continuam privados. Os avisos e fontes de terceiros, incluindo as alterações do plugin (LGPL), estão em `Licencas-e-Fontes-Terceiros-0.1.0-30.zip`.
