<div align="center">

<img src="assets/banner.svg" alt="SPTrack — Cadê o ônibus? Veja em tempo real." width="100%"/>

<br/>

[![Baixar a versão mais recente](https://img.shields.io/badge/%E2%AC%87%20Baixar%20a%20vers%C3%A3o%20mais%20recente-FF9F1C?style=for-the-badge&logo=android&logoColor=101014)](https://github.com/k4woruv/SPTrack-APP/releases/latest)
[![Usar no navegador](https://img.shields.io/badge/Usar%20no%20navegador-sptrack.com.br-292929?style=for-the-badge&logo=googlechrome&logoColor=white)](https://sptrack.com.br)
[![Instagram](https://img.shields.io/badge/Instagram-%40sptrack.app-292929?style=for-the-badge&logo=instagram&logoColor=white)](https://www.instagram.com/sptrack.app)

![Versão](https://img.shields.io/badge/vers%C3%A3o-7.1.1-FF9F1C?style=flat-square)
![Android](https://img.shields.io/badge/Android-8%20ou%20mais%20recente-3DDC84?style=flat-square&logo=android&logoColor=white)
![Tamanho](https://img.shields.io/badge/tamanho-27%20MB-292929?style=flat-square)
![Preço](https://img.shields.io/badge/pre%C3%A7o-gr%C3%A1tis%2C%20sem%20an%C3%BAncios-FF9F1C?style=flat-square)

**Ônibus de São Paulo e intermunicipal no mapa, linhas de metrô e trem, modo viagem porta a porta e favoritos.**
Feito para quem pega ônibus em São Paulo todo dia.

[Baixar](#-baixar-e-instalar) · [Recursos](#-o-que-tem-no-aplicativo) · [Atualização automática](#-atualiza%C3%A7%C3%A3o-autom%C3%A1tica) · [Fontes de dados](#-fontes-de-dados-e-cr%C3%A9ditos) · [Perguntas frequentes](#-perguntas-frequentes)

</div>

---

## ⬇ Baixar e instalar

> [!IMPORTANT]
> Este repositório guarda **só as versões oficiais do aplicativo Android** para baixar e instalar. O código do servidor e do aplicativo é privado e não fica aqui. Também dá para usar tudo pelo navegador, sem instalar nada: **[sptrack.com.br](https://sptrack.com.br)**.

1. Toque no botão **[Baixar a versão mais recente](https://github.com/k4woruv/SPTrack-APP/releases/latest)**.
2. Na página da versão, baixe o arquivo do aplicativo, com nome no formato `SPTrack-v<versão>.apk`.
3. Toque no arquivo baixado para instalar. Na primeira vez, o Android pode pedir permissão para instalar aplicativos de fora da loja: permita para o navegador ou gerenciador de arquivos que você usou, e confirme a instalação.
4. Pronto. Quem já tem o aplicativo instala por cima, sem perder favoritos nem login.

**Requisitos:** Android 8 ou mais recente, aparelho de 64 bits, que é praticamente todos os atuais. O aplicativo tem cerca de **27 MB** e não mostra anúncios.

## 🚌 O que tem no aplicativo

| Recurso | Como funciona |
| --- | --- |
| 🗺️ **Ônibus da capital ao vivo** | Posições em tempo real no mapa, com previsão de chegada nos pontos |
| 🔢 **Busca por prefixo** | Digite o prefixo como vem pintado no ônibus e o carro abre direto no mapa |
| 🌆 **Intermunicipal** | Linhas da região metropolitana com horários programados e tarifas |
| 🚇 **SPTrilhos** | Status das linhas de metrô, trem e monotrilho |
| 🧭 **Modo viagem** | Rota porta a porta, com acompanhamento do trajeto até descer |
| 📊 **Linhas mais movimentadas** | Passageiros por linha, com dados públicos da Prefeitura e da SPTrans |
| 🔔 **Avisos sem som** | Avisos das suas linhas e avisos gerais, sem barulho constrangedor |
| ⭐ **Favoritos e alertas** | Linhas e pontos favoritos, com login do Google para sincronizar |
| 🔄 **Atualização automática** | O próprio aplicativo avisa quando sai versão nova e baixa por aqui |

> [!NOTE]
> No intermunicipal, os horários são **programados**, não posições ao vivo. E os números de passageiros por linha têm defasagem de alguns dias: eles mostram quais linhas são mais movimentadas, não a lotação em tempo real.

## 🔄 Atualização automática

A partir da versão **7.1.1**, você não precisa voltar nesta página para atualizar:

```mermaid
flowchart LR
    A["Aplicativo abre"] --> B["Consulta o manifesto<br/>version.json deste repositório"]
    B --> C{"Tem versão<br/>mais nova?"}
    C -- "Não" --> D["Segue o uso normal"]
    C -- "Sim" --> E["Mostra o aviso com<br/>o que mudou"]
    E --> F["Baixa o arquivo e confere<br/>a impressão digital"]
    F --> G["Abre o instalador<br/>do Android"]
```

- A conferência automática acontece no máximo **uma vez por dia**, ao abrir o aplicativo.
- Em **Mais > Atualizações** dá para ligar ou desligar a verificação automática e tocar em **Verificar agora** quando quiser.
- Antes de instalar, o aplicativo confere a **impressão digital SHA-256**, o pacote e a assinatura do arquivo. Se qualquer coisa divergir, nada é instalado.
- Cada versão publicada também traz a impressão digital nas notas da versão, para quem quiser conferir o download manualmente.

## 📡 Fontes de dados e créditos

| Onde | Fonte |
| --- | --- |
| Ônibus da capital ao vivo | Olho Vivo, da SPTrans |
| Intermunicipal: horários e tarifas | ARTESP |
| SPTrilhos: status das linhas | **Dados: Trilhos Agora** |
| Passageiros por linha | Dados públicos da Prefeitura de São Paulo e da SPTrans |

Quando a fonte de posições ao vivo fica vazia, o aplicativo e o site avisam com honestidade em vez de fingir que não tem ônibus na rua.

## 🔒 Privacidade, resumida

- O login com o Google serve para sincronizar favoritos e alertas entre o site e o aplicativo.
- A localização é usada no aparelho para mostrar o mapa perto de você e acompanhar a viagem; o aplicativo não pede localização em segundo plano.
- Sem anúncios e sem venda de dados. Este resumo não substitui a política de privacidade do site.

## ❓ Perguntas frequentes

<details>
<summary><strong>Preciso instalar para usar o SPTrack?</strong></summary>

Não. Tudo funciona pelo navegador em [sptrack.com.br](https://sptrack.com.br). O aplicativo é para quem quer favoritos, alertas, modo viagem acompanhado e atualização automática no celular.

</details>

<details>
<summary><strong>Por que o aplicativo não está na loja do Android?</strong></summary>

Por enquanto a distribuição é direta por este repositório, de graça. O arquivo é assinado, cada versão traz a impressão digital para conferência e o próprio aplicativo verifica a atualização antes de instalar.

</details>

<details>
<summary><strong>O Android avisou sobre instalar de fora da loja. É seguro?</strong></summary>

Esse aviso aparece para qualquer aplicativo instalado fora da loja. Baixe somente da página oficial de versões deste repositório ou pelo botão no site [sptrack.com.br](https://sptrack.com.br), e confira a impressão digital SHA-256 nas notas da versão se quiser ter certeza.

</details>

<details>
<summary><strong>Como atualizo para a versão mais nova?</strong></summary>

Se você já está na versão 7.1.1 ou mais nova, o aplicativo avisa sozinho e baixa a atualização. Em **Mais > Atualizações**, o botão **Verificar agora** confere na hora. Quem está em versão mais antiga baixa a mais recente por aqui uma única vez, instalando por cima.

</details>

<details>
<summary><strong>Os ônibus intermunicipais aparecem ao vivo?</strong></summary>

Não. No intermunicipal o SPTrack mostra horários programados e tarifas da ARTESP. Posição ao vivo é dos ônibus da capital, pela fonte Olho Vivo da SPTrans.

</details>

## 👤 Sobre o projeto

O SPTrack é criado por **Luiz Felipe ([@thefuckingjez](https://github.com/k4woruv))**, como projeto independente e não oficial, **sem vínculo com a SPTrans ou com a ARTESP**.

Acompanhe as novidades no Instagram **[@sptrack.app](https://www.instagram.com/sptrack.app)** e use pelo navegador em **[sptrack.com.br](https://sptrack.com.br)**.

<div align="center">

<sub>Feito em São Paulo, para quem espera ônibus em São Paulo. 🚌</sub>

</div>
