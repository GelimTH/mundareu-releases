# Mundaréu

*A Terra Lembra.*

Sandbox de voxels em primeira pessoa, brasileiro da raiz à copa, para jogar só ou em roda de até oito pessoas. Um arquivo só, para Windows 10 e 11 de 64 bits, sem instalar nada.

**[Baixar o Mundaréu 1.3.3](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.exe)** · [Novidades desta versão](https://github.com/GelimTH/mundareu-releases/releases/latest) · [Como se joga](https://github.com/GelimTH/mundareu-releases/releases/latest/download/JOGAR.md)

![A capa de "Vida no Mato": folheto com tamanduá e filhote, tabuleta de galhos e folhagem em volta](imagens/capa.jpg)

## Instalar

1. Baixe o `mundareu.exe`, ponha numa pasta sua e abra com dois cliques.
2. O Windows pode avisar que não conhece o programa. Para seguir: **Mais informações**, depois **Executar assim mesmo**.
3. Seus mundos ficam na pasta `saves`, ao lado dele.

Quer conferir o arquivo antes de abrir? A soma certa está em `mundareu.exe.sha256`, na página da versão:

```powershell
Get-FileHash .\mundareu.exe
```

## Atualizar

Quem já joga não precisa baixar de novo: com internet, a capa avisa quando sai versão nova, mostra o que mudou, troca o executável e reabre o jogo. Preferindo à mão, substitua só o `mundareu.exe`. A pasta `saves` fica como está.

Vindo da 1.2.0 ou de antes, pode ser que o jogo não reabra sozinho desta vez. Feche-o e abra o `mundareu.exe` de novo: ele já vai estar na versão nova.

## O que há de novo na 1.3.3

![Folha de configurações do controle, com sensibilidade, zona morta e o que faz cada botão](imagens/controle.jpg)

- **Teclas do seu jeito** e **controle de Xbox ou PlayStation:** as dicas na tela acompanham o aparelho que está na sua mão.
- **Vídeo integrado mais folgado:** nitidez automática que procura manter 60 quadros por segundo.
- **Radar de sons,** opcional, para quem joga sem ouvir.
- **Importar mundo** de outra pasta, por botão ou arrastando.
- **Arcas que abrem a tampa, calha que carrega,** mapa no M, e uma dúzia de consertos.

![Radar de sons em volta da mira, com um sinal para cada direção](imagens/radar.jpg)

## Árvores novas, da 1.3.2

![Ipê-amarelo florido na beira de uma lagoa do pantanal](imagens/galhos.jpg)

Tronco a prumo, que afina da base larga ao topo, galhos curtos junto das folhas e copa cheia, com um jeito para cada espécie.

## Vida no Mato, da 1.3.0

- **Carinho e filhotes** para os bichos que você amansar.
- **Bicho que repara em bicho,** e vila que repara nos dois.
- **Formigueiros e cupinzeiros vivos,** e quem vive deles.
- **Boto-cor-de-rosa** nos rios.
- **Capa nova,** toda animada.
- A atualização pela capa agora fecha o jogo antigo e abre o novo sozinha, também no Windows 10.

| ![Mão fazendo carinho numa capivara mansa](imagens/carinho.jpg) | ![Boto-cor-de-rosa saltando no rio ao entardecer](imagens/boto.jpg) |
|---|---|

A lista inteira está na [página da versão](https://github.com/GelimTH/mundareu-releases/releases/latest).

## O jogo

![Cerrado de chapada de manhã](imagens/cerrado.jpg)

Você acorda numa rede, no meio do mato, com um folheto de cordel em branco no bolso. Ele vai se escrevendo conforme o que você vê, aprende e faz. A terra também anota.

- **Nove terras:** igapó, mata atlântica, cerrado de chapada, caatinga, pantanal, araucária, lençóis, mangue e mar, cada uma com relevo, solo, bichos e clima próprios.
- **Ofícios da terra:** taipa, adobe, forno de barro, forja, tacho; dez lavouras e doze árvores que se plantam.
- **Vilas com gente** que troca, ensina, conta causo e lembra de você.
- **Canoa e jangada** com vento e correnteza, e **engenhos de madeira** movidos a água, vento e braço.
- **Pesca** com briga de verdade: o peixe corre, cansa e tenta escapar na beira.
- **Do seu jeito:** sobrevivência em três durezas ou modo livre, trocáveis quando quiser, quatro níveis de imagem, do leve ao épico, e teclado, mouse ou controle.

| ![Roda d'água, eixos, guincho e moinho trabalhando](imagens/engenhos.jpg) | ![Jangada com vela, arca e lampião no pantanal](imagens/jangada.jpg) |
|---|---|

## Jogar junto

Abra seu mundo pela Pausa, em **Abrir para a rede**, e passe o endereço. Serve a rede de casa ou um túnel (Radmin, ZeroTier, Tailscale, Playit). Todos precisam da mesma versão.

## Requisitos

Windows 10 ou 11 de 64 bits e placa de vídeo com Vulkan ou DirectX 12. Joga-se sem internet; a rede só é usada para avisar de versão nova e para a roda, quando você abre uma.

## Achou um problema? Teve uma ideia?

**F8** em qualquer tela do jogo abre um formulário e guarda o relato na pasta `feedback`, ao lado do executável. Nada é enviado sozinho.
