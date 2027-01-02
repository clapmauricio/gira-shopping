# Gira Shopping

Jogo de shopping para Windows 10 em diante, feito para jogar de ouvido: som binaural de verdade, com fone de ouvido o mundo gira ao redor da cabeça, e fala pelo leitor de tela ativo, com a voz do Windows como reserva. São onze missões, duas voltas pelos departamentos e a escada rolante, num shopping grande para explorar andando, girando e escutando: fonte, lojas, escada rolante, a galinha e o cachorrinho soltos pelo pet shop e uma caixinha de música escondida entre as prateleiras. Todo objeto tem som próprio, do balcão do mercado às prateleiras, e o jogo fala seis idiomas: português, espanhol, inglês, francês, alemão e italiano, com a escolha na primeira abertura.

**Perdeu-se? Aperte C, de coordenadas.** A tecla C é a bússola falada do jogo: ela diz onde você está, para onde está virado, onde precisa chegar, a que distância fica o objetivo e qual é o próximo passo da missão, tudo numa fala só e sem custar ponto nenhum. A antiga tecla O continua funcionando e avisa da troca.

Cada tecla de ação faz uma coisa só: G pega e entrega, F fala, X examina, U usa, I diz o que você está carregando e Enter examina o que estiver ao alcance da mão. Errar tem consequência, em dois tamanhos: erro leve, como Enter ou X no lugar errado, tira 5 pontos e ensina a tecla ou o lugar certo; erro grave, como entregar a sacola ao cliente errado, entrar na sala errada do cinema ou cair da escada rolante, tira mais e rende advertência, e três advertências demitem, recontratam e recomeçam a missão. Explorar continua livre: olhar em volta, conversar, ouvir o ambiente e apertar C nunca punem. O placar pode ficar negativo, e etapas como pegar a sacola no mercado, chamar o grupo para seguir você e entrar na escada rolante agora valem 10 pontos.

A missão do grupo e da sessão da novela ganhou caminho falado: o próximo passo conta a rota inteira, a sala certa tem nome e, se o grupo ficar para trás, o jogo diz onde ele está e o grupo procura o caminho até você. Na escada rolante, o jogo avisa "Prepare-se" um segundo antes da hora de sair. A estação que você procura e a porta certa do cinema soam de mais longe e mais alto que as outras, para guiar pelo ouvido. Os textos dos seis idiomas foram revisados sem palavras internas de programador: o jogo sempre explica o que aconteceu e o próximo passo.

Idealizado por Maurício Silva. Organização e produção Meta Muse. Jogo produzido com inteligência artificial.

## Como baixar

Na área de releases deste repositório fica o ZIP do jogo portátil. Não precisa de conta no GitHub para baixar. Baixe a versão mais recente, descompacte a pasta Gira Shopping e abra o arquivo GiraShopping.exe dentro dela. O manual do jogador, LEIA-ME.html, fica na mesma pasta, com cópias nos seis idiomas em docs/.

## Atualização

A partir da versão 1.1.0, o jogo verifica se existe versão nova neste repositório. Havendo versão nova, ele pergunta em menu Sim ou Não antes de atualizar, abrindo no Não; a verificação automática já vem marcada nas configurações. Aceitando, o atualizador baixa o ZIP da release, confere o tamanho e a assinatura SHA-256, troca os arquivos preservando a partida salva e as configurações, e reabre o jogo na versão nova. Durante o download e a troca, Esc ou C na janela do atualizador cancela com segurança (dentro do jogo, C é a tecla de coordenadas): o que já baixou fica guardado para continuar depois, e cancelar no meio da troca desfaz tudo. Se algo falhar no meio, ele desfaz a troca e a versão anterior continua funcionando. Quem está numa versão anterior à 1.1.0 instala o pacote completo uma última vez, copiando o arquivo gira-shopping-save.json da pasta antiga para a nova para manter o progresso.
