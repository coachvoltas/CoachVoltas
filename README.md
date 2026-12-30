# CoachVoltas

**[English version](README.en.md)**

Um chefe de equipe para o Assetto Corsa. Ele fala no rádio onde você perdeu tempo, mostra a volta numa segunda tela e acerta o carro sozinho.

![A volta ao vivo na segunda tela](imagens/volta.png)

> Versão beta, usada por um grupo pequeno. Se achar um erro, veja [Deu erro?](#deu-erro)

## Baixar

Em **[Releases](../../releases)**, escolha um:

- `CoachVoltas-0.9.26.zip`: em português, com seis chefes de equipe.
- `CoachVoltas-0.9.26-EN.zip`: em inglês, com três vozes.

## O que ele faz

- **Compara cada curva** com o seu recorde, um adversário, o bot ou a volta de um amigo, e diz o motivo da perda: freou cedo, demorou a acelerar e assim por diante.
- **Fala no rádio**, com vozes gravadas que funcionam sem internet. Se preferir sem piada, marque "Só falas sérias".
- **Bip de freada** desde a primeira volta, em pista com linha de corrida. Depois se ajusta às suas voltas.
- **Modo copiloto**: canta as curvas como no rali e mostra a próxima na tela do jogo.
- **Acerta o carro**: pneus, asas, molas, amortecedores, barras, marchas, diferencial, freio e o que mais o carro deixar, com os dados do próprio carro. Num servidor público, só recomenda. Não toca no acerto que você fez.
- **Metas** Fácil, Médio e Difícil para qualquer pista e carro.
- **Replay do jogo** direto nos erros, nas disputas e na melhor volta, com câmera à escolha. Os 20 mais recentes ficam guardados.
- **Relatório de erros** com o mapa e os gráficos.
- **Tela no jogo** no estilo das transmissões: dá para arrastar, mudar de tamanho e tirar cada bloco.
- **Parada nos boxes**: o chefe chama por combustível ou pneu, ou você pede.
- **Correr com amigos em LAN**, até 16 pilotos: recorde dividido, rádio entre os pilotos, campeonato e download da pista ou do carro que faltar.
- **Modos drift e arrancada**, com pontos, tempos de troca de marcha e ranking por pista. O professor de drift desenha guias na pista e dá nota por curva.
- **Celular como segunda tela**, pelo navegador, no mesmo Wi-Fi.

## Precisa ter

- Assetto Corsa original, no PC. Não funciona no Competizione nem no EVO.
- Windows 10 ou 11.
- **[Content Manager](https://acstuff.club/app), para funcionar 100%.** Sem ele, não dá para entrar numa corrida em LAN nem assistir ao replay no jogo.
- Custom Shaders Patch (CSP), para o acerto automático, a LAN completa e o replay. Testado na versão 0.2.11.
- Um segundo monitor ajuda, mas não é obrigatório.

## Instalar

1. Baixe o `.zip` e feche o jogo.
2. Clique com o botão direito no `.zip` e escolha **Extrair Tudo**.
3. Na pasta que abriu, dê dois cliques em **Instalar**. Ele acha o jogo, copia o app, cria o atalho e abre o CoachVoltas.
4. Só na primeira vez: na pista, leve o mouse à borda direita e abra o CoachVoltas na lista.

O Windows pode avisar que não conhece o programa, porque ele não tem assinatura digital paga. Se você baixou desta página, clique em **Mais informações > Executar assim mesmo**. O instalador é um texto: dá para ler antes no Bloco de Notas.

Se o Instalar não funcionar, o `LEIA PRIMEIRO.txt` ensina a copiar as pastas à mão. O manual completo é o `LEIA-ME.txt`, na pasta do app.

## Atualizar e remover

Para atualizar, rode o **Instalar** da versão nova por cima. Os recordes ficam em `Documentos\Assetto Corsa\CoachVoltas\dados`, fora da pasta do jogo, e não se perdem.

Para remover, apague `apps\python\CoachVoltas`, `apps\lua\CoachVoltasAcerto` e `apps\lua\CoachVoltasTV`, na pasta do jogo.

## Bom saber

- **O Genésio fala palavrão.** Quem vem escolhido é o Tony. Para trocar: Ajustes > "Corrida agora".
- **LAN:** o melhor é todos na versão mais nova. Os PCs precisam estar na mesma rede. O programa pede para liberar a corrida no firewall do Windows e aceita só a sua rede.
- **Metas:** parte é calculada. O erro típico é de 1,5% e, em 1 de cada 10 casos, passa de 3,5%.
- **Pistas de ponto a ponto:** o app ainda não mede a volta nelas.
- **Pouco testados:** professor de drift, copiloto, celular e campeonato são novos.

## Deu erro?

Abra uma **Issue** com o que você estava fazendo, a pista, o carro, a versão do CSP e, se existirem em `apps\python\CoachVoltas`, os arquivos `erros.txt` e `vivo\janela.log`.

## Créditos

- Vozes em português geradas por IA com o [Qwen3-TTS](https://github.com/QwenLM/Qwen3-TTS), a partir de gravações de pessoas que autorizaram o uso neste app.
- Vozes em inglês geradas com o [Kokoro](https://github.com/hexgrad/kokoro), que não imitam ninguém do projeto.
- Parte dos tempos de referência: RSR Live Timing e Track Titan.
- Fontes Archivo, Barlow, Big Shoulders e Saira, licença SIL Open Font. A janela usa o WebView2, da Microsoft. Textos em [`licencas`](licencas).

Projeto de fã, sem ligação com a Kunos Simulazioni, o Content Manager ou o CSP.

## Uso

Grátis para uso pessoal. Não venda, não publique em outro site sem pedir e não use as vozes fora do app.
