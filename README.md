# SPTrack para Android

Ônibus de São Paulo e intermunicipal no mapa: onde está o seu ônibus, quando ele chega, linhas de metrô e trem, modo viagem porta a porta e favoritos. Grátis e sem anúncios.

Site: https://sptrack.com.br — dá para usar tudo pelo navegador, sem instalar nada. Este repositório guarda só as versões oficiais do aplicativo Android para baixar e instalar.

## Baixar e instalar

1. Abra a página de versões deste repositório: https://github.com/k4woruv/sptrack-app/releases
2. Na versão mais recente, baixe o arquivo `sptrack-<versão>.apk`.
3. Toque no arquivo baixado para instalar. Na primeira vez, o Android pode pedir permissão para instalar aplicativos de fora da loja: permita para o navegador ou gerenciador de arquivos que você usou, e confirme a instalação.
4. Pronto. A partir da versão 7.1.0, o próprio aplicativo avisa quando sair versão nova e baixa a atualização por aqui, sem você precisar voltar nesta página.

Requisitos: Android 8 ou mais recente, aparelho de 64 bits (praticamente todos os atuais).

## Sobre o projeto

O SPTrack é um projeto independente, sem vínculo com a SPTrans ou com a ARTESP. Na capital, as posições ao vivo vêm do Olho Vivo da SPTrans; no intermunicipal, os horários programados e as tarifas vêm da ARTESP; no SPTrilhos, o status das linhas de metrô, trem e monotrilho vem do Trilhos Agora.

Este repositório é só de distribuição: contém o instalador de cada versão e o manifesto `version.json`, que o aplicativo consulta para saber se há atualização. O código do servidor e do aplicativo é privado e não fica aqui.

Cada versão publicada traz a impressão digital SHA-256 do arquivo nas notas da versão, para quem quiser conferir o download. O aplicativo confere essa impressão digital automaticamente antes de instalar qualquer atualização.
