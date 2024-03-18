# Enunciado

Nessa semana, vimos que os processos de amostragem e quantização são realizados para converter dados contínuos (capturados por sensores de aquisição de imagens) em dados discretos, resultando na geração de imagens digitais.

A discretização converte uma função contínua f(s, t) em uma matriz bidimensional f(x, y) com MxN elementos, sendo:

M: Número de linhas da imagem.
N: Número de colunas da imagem.
(x, y): Coordenadas discretas.
x = 0, 1, 2, …, M – 1.
y = 0, 1, 2, …, N – 1.
Cada elemento da matriz bidimensional (e da imagem digital) corresponde a um pixel.

No entanto, quando trabalhamos com arquivos de imagem (isto é, o conteúdo desses arquivos é interpretado como a representação de uma imagem digital), eles raramente armazenam apenas as informações dos pixels que formam a imagem.

Sabendo disso, escolha um formato de arquivo de imagem e descreva como o conteúdo do arquivo é organizado. Na descrição, detalhe as principais seções do formato de arquivo de imagem escolhido.

Lembre-se de incluir todas as referências consultadas (livros, links de artigos, vídeos, etc.) e identificar todas as pessoas do grupo.

Publique o resultado dessa atividade no blog.

Dica:
O livro “Encyclopedia of Graphics File Formats” (Murray e vanRyper, 1996) é uma ótima referência e está disponível online sob licença Creative Commons.

# Resposta
definição:
JPEG é a abreviação de Joint Photographic Experts Group, uma organização internacional que padronizou o formato no fim dos anos 80 e no começo dos anos 90. Ele é formato padrão de imagens digitais desde quando os fotógrafos começaram a tirar e armazenar fotos em câmeras digitais e outros dispositivos de reprografia.

História: 
Em 1986, a tecnologia dos monitores não permitia a exibição de imagens na tela. Foi aí que um grupo chamado Organização Internacional para Padronização (ISO) começou a pensar em maneiras de levar imagens realistas a telas pequenas no mundo todo.

Na mesma época, o Joint Photographic Experts Group (JPEG) foi lançado e criou um padrão próprio para compactar arquivos de imagem no computador médio. Esse formato apresentou o conceito de compactação com perdas, que removia dados visuais invisíveis ao olho humano e equilibrava a variação de cores.

Os arquivos JPEG se popularizaram com o surgimento das câmeras digitais e da World Wide Web. Agora, todo mundo pode tirar e armazenar fotos em arquivos pequenos o suficiente para caber no armazenamento limitado das câmeras, além de oferecer uma boa exibição. Outro recurso importante é capacidade de o JPEG armazenar metadados, como o local e a hora em que a foto foi tirada, além de configurações da câmera.

Fotógrafos experientes ainda não usam tanto o formato JPEG porque querem manter todos os detalhes da imagem para pós-processamento ou impressão. No entanto, esse tipo de arquivo continua sendo muito popular.

Vantagens: 
-Os arquivos JPEG são considerados o formato de arquivo de imagem mais reconhecido no mundo todo e são compatíveis com a maioria dos navegadores, softwares e aplicativos.
-Os tamanhos menores de arquivos permitem transferência e acesso rápidos para visualização online. Com o descarte inteligente de todas as cores que o olho humano não reconhece, o que se chama de compactação com perdas, os JPEGs reduzem o tamanho do arquivo o máximo possível. Em comparação com formatos sem perdas, como GIFs, os arquivos JPEG são consideravelmente menores.
-O pós-processamento é mais fácil porque o balanço de branco e a saturação nas imagens JPEG são definidos com o clique do obturador.

Desvantagens:
-A compressão com perdas economiza espaço, mas ao lidar com imagens muito compactadas, a qualidade pode ser afetada. Imagens com bordas e linhas claras perderão um pouco de nitidez na compactação.
-Perder tantos dados pode causar posterização, ou seja, a perda da transição suave entre cores, de modo que a imagem tenha mais blocos e seja mais abrupta. Outro possível efeito é a presença de artefatos, como serrilhado nas bordas, glow ou ruído, que podem afetar bastante a qualidade da imagem. Os fotógrafos podem evitar imprevistos de artefatos e posterização salvando formatos no formato raw.

bibliografia: 
-https://www.adobe.com/br/creativecloud/file-types/image/raster/jpeg-file.html