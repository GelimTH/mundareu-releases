# Mundaréu

*A Terra Lembra.*

Sandbox de voxels em primeira pessoa, brasileiro da raiz à copa, para jogar só ou em roda de até oito pessoas. Um arquivo só, para Windows 10 e 11 de 64 bits, sem instalar nada.

**[Baixar o Mundaréu 1.3.6](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.exe)** · [Novidades desta versão](https://github.com/GelimTH/mundareu-releases/releases/latest) · [Como se joga](https://github.com/GelimTH/mundareu-releases/releases/latest/download/JOGAR.md)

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

## O que há de novo na 1.3.6

Uma versão de consertos e acabamento, com três pedidos de quem joga.

- **Biomas extensos:** ao criar um mundo, dá para escolher uma terra em que cada bioma vai três vezes mais longe e as serras sobem mais.
- **Conversa com histórico:** **T** abre, só ou em roda, e nela fica tudo o que passou por escrito: falas, avisos e conquistas.
- **Fogo amigo, se a roda quiser:** vem desligado, e quem abriu liga e desliga quando quiser.
- **Consertos:** ninguém mais fica preso ao abrir a conversa andando, o chiado que crescia com o tempo de jogo acabou, e ferramentas e armas voltam ao tamanho certo na mão de quem joga com você.

| ![A conversa aberta: falas de cada pessoa, avisos do jogo e o campo de escrever](imagens/conversa.jpg) | ![Novo mundo: modo, dificuldade e a escolha entre a terra de sempre e os biomas extensos](imagens/terra.jpg) |
|---|---|

A lista inteira está na [página da versão](https://github.com/GelimTH/mundareu-releases/releases/latest).

## Antes disso, em Vida no Mato

- **1.3.5:** rodas que se acham sozinhas na rede, lugares salvos e chat de voz para quem quiser.
- **1.3.4:** telas com desenho e cor, controle completo com navegação por foco, teste de desempenho, mais vida no rio, roça e pomar novos, vento que se vê e arco em três pontos.
- **1.3.3:** teclas à escolha, radar de sons para quem joga sem ouvir, mundo importado de outra pasta, arcas que abrem a tampa e calha que carrega.
- **1.3.2:** árvores redesenhadas, com um jeito para cada espécie.
- **1.3.0:** carinho e filhotes para os bichos que você amansar, bicho que repara em bicho, formigueiros vivos, boto-cor-de-rosa nos rios e capa animada.

| ![Entrar em rede: rodas achadas na rede, com nome do mundo, quem abriu, gente, sinal e cadeado](imagens/entrar.jpg) | ![Folha Voz das Configurações, com o teste do microfone](imagens/voz.jpg) |
|---|---|
| ![Guia "Como se joga" em abas, com cartões ilustrados](imagens/guia.jpg) | ![Laudo do teste de desempenho, com as quatro cenas e o conselho de nível](imagens/desempenho.jpg) |
| ![Jangada com a vela aberta e o vento riscado no ar](imagens/vento.jpg) | ![Os três pontos de puxada do arco, do começo à corda toda atrás](imagens/arco.jpg) |
| ![Mão fazendo carinho numa capivara mansa](imagens/carinho.jpg) | ![Ipê-amarelo florido na beira de uma lagoa do pantanal](imagens/galhos.jpg) |

## O jogo

![Cerrado de chapada de manhã](imagens/cerrado.jpg)

Você acorda numa rede, no meio do mato, com um folheto de cordel em branco no bolso. Ele vai se escrevendo conforme o que você vê, aprende e faz. A terra também anota.

- **Nove terras:** igapó, mata atlântica, cerrado de chapada, caatinga, pantanal, araucária, lençóis, mangue e mar, cada uma com relevo, solo, bichos e clima próprios.
- **Ofícios da terra:** taipa, adobe, forno de barro, forja, tacho; doze lavouras e quinze árvores que se plantam.
- **Vilas com gente** que troca, ensina, conta causo e lembra de você.
- **Canoa e jangada** com vento e correnteza, e **engenhos de madeira** movidos a água, vento e braço.
- **Pesca** com briga de verdade: o peixe corre, cansa e tenta escapar na beira.
- **Do seu jeito:** sobrevivência em três durezas ou modo livre, trocáveis quando quiser, quatro níveis de imagem, do Leve ao Épico, e teclado, mouse ou controle.

| ![Roda d'água, eixos, guincho e moinho trabalhando](imagens/engenhos.jpg) | ![Boto-cor-de-rosa saltando no rio ao entardecer](imagens/boto.jpg) |
|---|---|

## Jogar junto

1. Quem tem o mundo abre a Pausa e escolhe **Abrir para a rede**.
2. Os outros, na capa, escolhem **Entrar em rede**. Na mesma rede, de casa ou por Radmin, ZeroTier e parecidos, a roda já está na lista; por túnel com endereço próprio, como o Playit, use **Conexão direta**.

Cabem até oito pessoas, e todas precisam da mesma versão. O chat de voz é opcional: cada um liga o seu na Pausa.

## Requisitos

Windows 10 ou 11 de 64 bits e placa de vídeo com Vulkan ou DirectX 12. Joga-se sem internet; a rede só é usada para avisar de versão nova e para a roda, quando você abre, procura ou visita uma. O microfone só se abre com o chat de voz ligado numa roda, ou no teste dele.

## Achou um problema? Teve uma ideia?

**F8** em qualquer tela do jogo abre um formulário e guarda o relato na pasta `feedback`, ao lado do executável. Nada é enviado sozinho.
