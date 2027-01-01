# Mundaréu

*A Terra Lembra.*

Sandbox de voxels em primeira pessoa, brasileiro da raiz à copa, para jogar só ou em roda de até oito pessoas. No computador, um arquivo só, para Windows 10 e 11 de 64 bits, sem instalar nada. No celular, um APK para Android. Os dois jogam juntos, no mesmo mundo.

**Baixar o Mundaréu 1.4.7: [para Windows](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.exe) · [para Android](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.apk)**

[Novidades desta versão](https://github.com/GelimTH/mundareu-releases/releases/latest) · [Como se joga](https://github.com/GelimTH/mundareu-releases/releases/latest/download/JOGAR.md)

![A capa de "O Mato Escuta": folheto com lua cheia, onça no galho e fogueira entre as casas, sobre uma esteira trançada](imagens/capa.jpg)

## Instalar no computador

1. Baixe o `mundareu.exe`, ponha numa pasta sua e abra com dois cliques.
2. O Windows pode avisar que não conhece o programa. Para seguir: **Mais informações**, depois **Executar assim mesmo**.
3. Seus mundos ficam na pasta `saves`, ao lado dele.

Quer conferir o arquivo antes de abrir? A soma certa está em `mundareu.exe.sha256`, na página da versão:

```powershell
Get-FileHash .\mundareu.exe
```

## Instalar no celular

Precisa de Android 8 em diante, em aparelho de 64 bits com Vulkan.

1. No navegador do celular, baixe o [`mundareu.apk`](https://github.com/GelimTH/mundareu-releases/releases/latest/download/mundareu.apk). Ele avisa que o arquivo pode ser nocivo, como avisa de todo APK: confira que vem de `github.com` e toque em **Baixar mesmo assim**.
2. Toque no arquivo. Na primeira vez, o Android pergunta se o navegador pode instalar aplicativos: permita, instale e desligue a permissão em seguida.
3. Se o Play Protect recomendar a verificação, toque em **Verificar app** e depois em **Instalar**.
4. Abra o Mundaréu. Ele só pede licença de internet, e joga-se sem ela.

Não é preciso desligar o Play Protect nem ligar opção de desenvolvedor. Se alguém pedir isso, não é daqui. A soma do arquivo está em `mundareu.apk.sha256.txt`, na página da versão.

## Atualizar

Quem já joga não precisa baixar de novo: com internet, a capa avisa quando sai versão nova, mostra o que mudou, troca o executável e reabre o jogo. Preferindo à mão, substitua só o `mundareu.exe`. A pasta `saves` fica como está.

Vindo da 1.2.0 ou de antes, pode ser que o jogo não reabra sozinho desta vez. Feche-o e abra o `mundareu.exe` de novo: ele já vai estar na versão nova.

No celular, o mesmo aviso chama o navegador, que baixa o arquivo novo. Toque nele: entra por cima do velho, com os mundos no lugar. Não desinstale para atualizar, porque desinstalar apaga os mundos.

## O que há de novo na 1.4.7

Para pescar, solte a isca sobre a vara na cinta. A quantidade aparece junto à barra. Também vale deixar a isca ao lado da vara ou levar minhocas na mochila.

![Vara de pesca com sete grãos de milho na cinta](imagens/pesca_147.png)

A bateia ganhou corpo e gira na mão ao lavar o cascalho. Para construir, agora há lajes e escadas de pinho e de pau-brasil.

![Escadas e lajes nas duas cores de madeira](imagens/madeiras_147.png)

Na Padrão, a noite está mais movimentada. Na Áspera, a fome e o perigo aumentam e a recuperação é mais lenta. Na Calma, dá para apreciar a vista e guardar tudo ao cair.

### Também na 1.4.6

Ao mergulhar, a vista se acostuma aos poucos. Espere quatro segundos e veja o que dá para distinguir no fundo do rio.

O barco vazio espera por você. Quem rema vê as mãos acompanhando o cabo, inclusive em roda. Em terra nova, as aldeias ganham trilhas com degraus mais estreitos e as pontes suspensas ficam mais distantes umas das outras.

![Duas pessoas remando na canoa](imagens/canoa_146.png)

### Também na 1.4.5

- **Engenho das Duas Lidas:** uma oficina de telhas de barro espera por você no Cerrado de Chapada. Experimente as máquinas a sós ou em roda.

![Oficina entre ipês no Cerrado](imagens/engenho_externo.png)

![Máquinas da oficina](imagens/engenho_interno_mecanismo.png)

### Também na 1.4.4

- **Mesa de comer:** três tábuas e dois gravetos na bancada. Com comida na mão, um toque põe um prato, até quatro; de mão vazia, você se serve.
- **Comer junto:** sentado, a mesma comida rende mais, e com mais alguém sentado em volta todos levantam descansados. Em rede, cada um vê o que o outro serviu.
- **Casas mobiliadas:** nas vilas de terra que você ainda não viu, a mesa da casa é de verdade.
- **Arca e cesto em desenho:** as quatro ações de uma vez só viraram ícones pequenos, com o nome no ponteiro, no foco do controle ou no dedo parado.

| ![Mesa comprida de madeira com dois pratos servidos e um banco diante dela](imagens/mesa.jpg) | ![Arca aberta com quatro ícones no pé da folha e o nome de um deles à vista](imagens/arca.jpg) |
|---|---|

A lista inteira está na [página da versão](https://github.com/GelimTH/mundareu-releases/releases/latest).

## Antes disso

- **1.4.3:** pontes suspensas na serra de basalto, arca sem trabalho, folha de acessibilidade e mapa que aponta o lugar indicado.
- **1.4.2:** barba, bonés e roupas novas no Vestiário, rocha redesenhada, Pedregulho e calor e frio que se explicam.
- **1.4.1:** o Vestiário, a coruja e a onça no mundo, capivara e jacaré na mesma margem, vilas e aldeias refeitas, porta em par e tora deitada.
- **1.4.0, O Mato Escuta:** as primeiras aldeias, gente nova nas vilas, balões de fala, banco e tronco que servem de assento, modo foto e nuvens com volume.
- **1.3.8:** botões de toque que se arrastam para onde o dedo alcança, cruz no meio da tela em qualquer modo e pulo automático.
- **1.3.7:** o Mundaréu no celular, na mesma roda do computador, com três jeitos de jogar com os dedos.
- **1.3.6:** biomas extensos para quem quer terra maior, conversa com histórico, fogo amigo se a roda quiser e uma leva de consertos.
- **1.3.5:** rodas que se acham sozinhas na rede, lugares salvos e chat de voz para quem quiser.
- **1.3.4:** telas com desenho e cor, controle completo com navegação por foco, teste de desempenho, mais vida no rio, roça e pomar novos, vento que se vê e arco em três pontos.
- **1.3.3:** teclas à escolha, radar de sons para quem joga sem ouvir, mundo importado de outra pasta, arcas que abrem a tampa e calha que carrega.
- **1.3.2:** árvores redesenhadas, com um jeito para cada espécie.
- **1.3.0:** carinho e filhotes para os bichos que você amansar, bicho que repara em bicho, formigueiros vivos, boto-cor-de-rosa nos rios e capa animada.

| ![Ponte suspensa de madeira, com lampiões nos esteios, sobre um vale de basalto](imagens/ponte.jpg) | ![Praça de vila com a igreja ao fundo e a entrada livre](imagens/entrada.jpg) |
|---|---|
| ![Doze moradores de barba, boné, boina, colete, suspensório e bermuda](imagens/vestiario_novos.jpg) | ![Pedregulho, pedra lavrada e rocha, lado a lado](imagens/pedras.jpg) |
| ![Vestiário: a pessoa no espelho, de flor no cabelo e saia rodada, e as escolhas de roupa ao lado](imagens/vestiario.jpg) | ![Capivaras deitadas ao sol na beira da água, ao lado de um jacaré](imagens/margem.jpg) |
| ![Vila de palafitas vista do alto: casas de telha e madeira sobre a água](imagens/vila.jpg) | ![Aldeia: casas de palha em volta do terreiro](imagens/aldeia.jpg) |
| ![Praça de vila ao cair da tarde, com gente sentada em volta do fogo e a capela ao fundo](imagens/praca.jpg) | ![O Vestiário no celular](imagens/vestiario_celular.jpg) |
| ![Um contador de causos sentado na praça da vila, com um balão de fala em cima da cabeça](imagens/balao.jpg) | ![Modo foto: a câmera solta, com as réguas de lente e distância embaixo](imagens/modo_foto.jpg) |
| ![No celular: alavanca de corda, botões de madeira e a cruz no meio da tela](imagens/hud_celular.jpg) | ![Personalizar HUD: um botão escolhido, com as réguas de tamanho e opacidade](imagens/personalizar_celular.jpg) |
| ![A conversa aberta: falas de cada pessoa, avisos do jogo e o campo de escrever](imagens/conversa.jpg) | ![Novo mundo: modo, dificuldade e a escolha entre a terra de sempre e os biomas extensos](imagens/terra.jpg) |
| ![Entrar em rede: rodas achadas na rede, com nome do mundo, quem abriu, gente, sinal e cadeado](imagens/entrar.jpg) | ![Folha Voz das Configurações, com o teste do microfone](imagens/voz.jpg) |
| ![Guia "Como se joga" em abas, com cartões ilustrados](imagens/guia.jpg) | ![Laudo do teste de desempenho, com as quatro cenas e o conselho de nível](imagens/desempenho.jpg) |
| ![Jangada com a vela aberta e o vento riscado no ar](imagens/vento.jpg) | ![Os três pontos de puxada do arco, do começo à corda toda atrás](imagens/arco.jpg) |
| ![Mão fazendo carinho numa capivara mansa](imagens/carinho.jpg) | ![Ipê-amarelo florido na beira de uma lagoa do pantanal](imagens/galhos.jpg) |

## O jogo

![Cerrado de chapada de manhã](imagens/cerrado.jpg)

Você acorda numa rede, no meio do mato, com um folheto de cordel em branco no bolso. Ele vai se escrevendo conforme o que você vê, aprende e faz. A terra também anota.

- **Nove terras:** igapó, mata atlântica, cerrado de chapada, caatinga, pantanal, araucária, lençóis, mangue e mar, cada uma com relevo, solo, bichos e clima próprios.
- **Ofícios da terra:** taipa, adobe, forno de barro, forja, tacho; doze lavouras e quinze árvores que se plantam.
- **Vilas e aldeias com gente** que troca, ensina, conta causo e lembra de você.
- **Canoa e jangada** com vento e correnteza, e **engenhos de madeira** movidos a água, vento e braço.
- **Pesca** com briga de verdade: o peixe corre, cansa e tenta escapar na beira.
- **Do seu jeito:** sobrevivência em três durezas ou modo livre, trocáveis quando quiser, quatro níveis de imagem, do Leve ao Épico, e teclado, mouse, controle ou os dedos.

| ![Roda d'água, eixos, guincho e moinho trabalhando](imagens/engenhos.jpg) | ![Boto-cor-de-rosa saltando no rio ao entardecer](imagens/boto.jpg) |
|---|---|

## Jogar junto

1. Quem tem o mundo abre a Pausa e escolhe **Abrir para a rede**.
2. Os outros, na capa, escolhem **Entrar em rede**. Na mesma rede, de casa ou por Radmin, ZeroTier e parecidos, a roda já está na lista; por túnel com endereço próprio, como o Playit, use **Conexão direta**.

Cabem até oito pessoas, no PC ou no celular, e todas precisam da mesma versão, no caso a 1.4.7. Se a roda não aparecer na lista, a **Conexão direta** entra do mesmo jeito, com o endereço que a folha de quem abriu mostra. O chat de voz é opcional e, por enquanto, só no PC: cada um liga o seu na Pausa.

![No computador: quem entrou pelo celular está ali, de camisa azul, e fala na conversa](imagens/junto_pc.jpg)

## Requisitos

- **Computador:** Windows 10 ou 11 de 64 bits e placa de vídeo com Vulkan ou DirectX 12. Sem nenhum dos dois, o jogo ainda tenta o OpenGL, sem garantia.
- **Celular:** Android 8 em diante, 64 bits, com Vulkan.

Joga-se sem internet; a rede só é usada para avisar de versão nova e para a roda, quando você abre, procura ou visita uma. O microfone só se abre com o chat de voz ligado numa roda, ou no teste dele.

## Achou um problema? Teve uma ideia?

**F8** em qualquer tela do jogo abre um formulário e guarda o relato na pasta `feedback`, ao lado do executável. No celular, o botão **Bug ou ideia** está na capa e na Pausa, e o relato já fica copiado, pronto para colar. Nada é enviado sozinho.
