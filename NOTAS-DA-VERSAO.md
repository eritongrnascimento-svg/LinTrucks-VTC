# LinTrucks VTC 0.1.0-29 — Linux

Corrige viagens classificadas como Arcade por engano e cargas que não apareciam no portal. Traz visual novo e a aba **Sobre**.

## Erros encontrados e corrigidos no cliente Linux

- **Viagem registrada como Arcade com o perfil certo no jogo:** o cliente só procurava o jogo na biblioteca principal do Steam. Com o ETS2/ATS instalado em outro disco, ele não lia as configurações de simulação e usava Arcade. Agora ele procura em todas as bibliotecas do Steam e avisa na aba **Perfil** quando não encontra o registro do jogo.
- **Classe antiga na viagem nova:** a sessão guardava a classe anterior depois da troca de perfil.
- **Carga sem registro completo no portal:** carga, origem e destino não chegavam em todas as viagens.
- **Opções de terminal do AppImage:** uma quebra de linha errada no iniciador corrompia a última opção digitada, como `--instalar-dependencias` e `--verificar-perfil`.

## Erros encontrados e corrigidos no portal

- Reenvios do cliente podiam trocar a classe de uma viagem já terminada.
- A tela podia mostrar uma receita estimada diferente do valor pago. Os pagamentos estavam certos; a exibição foi corrigida.
- A perda de pontos por ficar sem jogar foi removida e os pontos descontados foram devolvidos.
- As viagens antigas em que foi possível comprovar a classe escolhida foram reclassificadas.

## Novidades

- Visual novo, com aparência escura (padrão) ou clara em **Configurações**.
- Aba **Sobre**, com versão, desenvolvedor, contato, licença e componentes de terceiros.

## Plugin de telemetria

É o mesmo da 0.1.0-28. O jogo carregou esse plugin sem falha no **ETS2 1.62.4.2** (jogo pelo Proton). O ATS e o ETS2 nativo para Linux não foram testados nesta versão.

## Windows

Não há mudança no Windows. O instalador incluído continua sendo o 0.1.0-28.

## Instalação

Feche o jogo e o cliente antes de atualizar. Use o AppImage, o `.deb` (Debian 12+/Ubuntu 22.04+) ou o `.rpm` (Fedora 45) e confira o `SHA256SUMS.txt`. Os fontes do VTC continuam privados. Os avisos e fontes de terceiros, incluindo as alterações do plugin (LGPL), estão em `Licencas-e-Fontes-Terceiros-0.1.0-29.zip`.
