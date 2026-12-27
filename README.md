# Mundaréu

*A Terra Lembra.*

Sandbox de voxels em primeira pessoa, brasileiro da raiz à copa, para jogar só ou em roda de até oito pessoas. Um arquivo só, para Windows 10 e 11 de 64 bits, sem instalar nada.

**[Baixar o Mundaréu 1.3.5](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.exe)** · [Novidades desta versão](https://github.com/GelimTH/mundareu-releases/releases/latest) · [Como se joga](https://github.com/GelimTH/mundareu-releases/releases/latest/download/JOGAR.md)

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

## O que há de novo na 1.3.5

![Entrar em rede: rodas achadas na rede, com nome do mundo, quem abriu, gente, sinal e cadeado](imagens/entrar.jpg)

- **Rodas que se acham sozinhas:** quem abre o mundo aparece na lista de quem está na mesma rede, de casa ou por Radmin, ZeroTier e parecidos. É clicar e entrar.
- **Salvos e recentes,** para voltar a um lugar sem digitar endereço, e **Conexão direta** para os túneis.
- **Chat de voz, para quem quiser:** desligado de fábrica, por proximidade ou de todo lugar, com tecla para falar ou microfone aberto, teste do microfone e botão para calar cada pessoa.
- **Consertos:** a seta do mouse volta sempre que você larga o controle, e Ver longe limpa a tela de novo.

| ![Folha Voz das Configurações, com o teste do microfone](imagens/voz.jpg) | ![A roda vista por dentro: quem está, quem fala e o botão de calar](imagens/roda.jpg) |
|---|---|

A lista inteira está na [página da versão](https://github.com/GelimTH/mundareu-releases/releases/latest).

## Antes disso, em Vida no Mato

- **1.3.4:** telas com desenho e cor, controle completo com navegação por foco, teste de desempenho, mais vida no rio, roça e pomar novos, vento que se vê e arco em três pontos.
- **1.3.3:** teclas à escolha, radar de sons para quem joga sem ouvir, mundo importado de outra pasta, arcas que abrem a tampa e calha que carrega.
- **1.3.2:** árvores redesenhadas, com um jeito para cada espécie.
- **1.3.0:** carinho e filhotes para os bichos que você amansar, bicho que repara em bicho, formigueiros vivos, boto-cor-de-rosa nos rios e capa animada.

| ![Guia "Como se joga" em abas, com cartões ilustrados](imagens/guia.jpg) | ![Laudo do teste de desempenho, com as quatro cenas e o conselho de nível](imagens/desempenho.jpg) |
|---|---|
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
