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

## História: 
Em 1986, a tecnologia dos monitores não permitia a exibição de imagens na tela. Foi aí que um grupo chamado Organização Internacional para Padronização (ISO) começou a pensar em maneiras de levar imagens realistas a telas pequenas no mundo todo.

Na mesma época, o Joint Photographic Experts Group (JPEG) foi lançado e criou um padrão próprio para compactar arquivos de imagem no computador médio. Esse formato apresentou o conceito de compactação com perdas, que removia dados visuais invisíveis ao olho humano e equilibrava a variação de cores.

Os arquivos JPEG se popularizaram com o surgimento das câmeras digitais e da World Wide Web. Agora, todo mundo pode tirar e armazenar fotos em arquivos pequenos o suficiente para caber no armazenamento limitado das câmeras, além de oferecer uma boa exibição. Outro recurso importante é capacidade de o JPEG armazenar metadados, como o local e a hora em que a foto foi tirada, além de configurações da câmera.

Fotógrafos experientes ainda não usam tanto o formato JPEG porque querem manter todos os detalhes da imagem para pós-processamento ou impressão. No entanto, esse tipo de arquivo continua sendo muito popular.

## Vantagens: 
<p>-Os arquivos JPEG são considerados o formato de arquivo de imagem mais reconhecido no mundo todo e são compatíveis com a maioria dos navegadores, softwares e aplicativos.</p>
<p>-Os tamanhos menores de arquivos permitem transferência e acesso rápidos para visualização online. Com o descarte inteligente de todas as cores que o olho humano não reconhece, o que se chama de compactação com perdas, os JPEGs reduzem o tamanho do arquivo o máximo possível. Em comparação com formatos sem perdas, como GIFs, os arquivos JPEG são consideravelmente menores.</p>
<p>-O pós-processamento é mais fácil porque o balanço de branco e a saturação nas imagens JPEG são definidos com o clique do obturador.</p>

## Desvantagens:
<p>-A compressão com perdas economiza espaço, mas ao lidar com imagens muito compactadas, a qualidade pode ser afetada. Imagens com bordas e linhas claras perderão um pouco de nitidez na compactação.</p>
<p>-Perder tantos dados pode causar posterização, ou seja, a perda da transição suave entre cores, de modo que a imagem tenha mais blocos e seja mais abrupta. Outro possível efeito é a presença de artefatos, como serrilhado nas bordas, glow ou ruído, que podem afetar bastante a qualidade da imagem. Os fotógrafos podem evitar imprevistos de artefatos e posterização salvando formatos no formato raw.</p>

## Joint Photographic Experts Group (JPEG)
<p>-Ferramenta de compressão para dados de imagem contínua e multimídia.</p>
<p>-Implementação padrão usa um esquema de codificação baseado no algoritmo de Transformada Cosseno Discreta (DCT).</p>

## Divisão de Imagens em Azulejos (Tiles)
<p>-Permite aplicar diferentes esquemas de compressão a partes diferentes de uma imagem para alcançar uma taxa de compressão ideal.</p>
<p>-Tiles permitem uma decodificação e descompressão mais rápida de imagens maiores.</p>
<p>-Formatos de arquivo que suportam tiles incluem informações sobre quantidade, tamanho e posição dos tiles.</p>

## Problemas com o Ambiente de Exibição
<p>-Problemas de exibição gráfica podem ser corrigidos ajustando o ambiente de exibição.</p>
<p>-Instalar drivers de software adequados ou atualizar programas de exibição pode resolver problemas de exibição.</p>
<p>-Um programa de exibição deve verificar se compreende o formato dos dados que está lendo.</p>

## Compressão de Dados - Transformada Cosseno Discreta (DCT)
<p>-Algoritmos de compressão definem apenas como os dados são codificados, não como são armazenados em disco.</p>
<p>-JPEG é um dos principais métodos de compressão de imagem.</p>

## JPEG em Perspectiva
<p>-JPEG é uma coleção de métodos de compressão de imagem.</p>
<p>-Pode produzir imagens muito pequenas, mas de baixa qualidade, ou imagens de alta qualidade, mas ainda comprimidas.</p>
<p>-É um método de compressão com perdas, projetado para descartar informações que o olho humano não percebe facilmente.</p>
<p>-JPEG é eficaz para comprimir imagens fotográficas de 24 bits.</p>

## JPEG Baseline
<p>-Define um subconjunto mínimo do padrão JPEG, usando um esquema de codificação baseado na Transformada Cosseno Discreta (DCT).</p>
<p>-Algoritmos baseados em DCT são sempre lossy por natureza, mas eficazes para compressão de imagens contínuas.</p>


## Descompressão JPEG

<p>-O algoritmo JPEG pode codificar imagens que usam qualquer tipo de espaço de cor.</p>
<p>-O JPEG codifica cada componente de cor em um modelo de cor separado, independente de modelos de espaço de cor como RGB, HSI ou CMY.</p>
<p>-As melhores taxas de compressão são alcançadas usando um espaço de cor de luminância/crominância, como YUV ou YCbCr.</p>

## Reduzir as amostras dos componentes de crominância
<p>-Explorar a menor sensibilidade do olho humano à informação de crominância reduzindo o número de pixels para os canais de crominância.</p>
<p>-O JPEG permite a escolha de diferentes razões de amostragem para os canais de crominância.</p>

## Aplicar uma Transformada Cosseno Discreta
<p>-A imagem é dividida em blocos de 8x8 pixels e uma DCT é aplicada a cada bloco.</p>
<p>-A DCT converte a representação espacial da imagem em um mapa de frequência.</p>

## Quantizar cada bloco
<p>-Para descartar uma quantidade apropriada de informação, o compressor divide cada valor de saída da DCT por um "coeficiente de quantização" e arredonda o resultado para um inteiro.</p>
<p>-Cada posição do bloco de saída da DCT tem seu próprio coeficiente de quantização.</p>
<p>-Esta etapa é controlada pelo ajuste de "qualidade" da maioria dos compressores JPEG.</p>

## Codificar os coeficientes resultantes
<p>-Os coeficientes resultantes contêm uma quantidade significativa de dados redundantes.</p>
<p>-A compressão de Huffman remove as redundâncias de forma lossless, resultando em dados JPEG menores.</p>
<p>-Uma extensão opcional para o JPEG permite o uso de codificação aritmética em vez de Huffman.</p>


## Bibliografia: 
<p>-https://www.adobe.com/br/creativecloud/file-types/image/raster/jpeg-file.html</p>
<p>-Encyclopedia of Graphics File Formats, Murray e vanRyper, 1996.</p>
<p>-Pennebaker, William B. and joan L. Mitchell, ]PEG: Still Image Data Compression Standard, Van Nostrand Reinhold, New York, 1993. </p>