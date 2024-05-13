# Atividade 

Faça uma pesquisa sobre APIs gráficas e elabore um texto descrevendo os resultados da pesquisa.

O seu texto deve conter:

Uma breve descrição da API gráfica que você selecionou para a pesquisa;
Como a pipeline é documentada pelos desenvolvedores da API;
Quais linguagens de shading (shaders) são suportadas pela API;
Um exemplo de código que demonstra o uso da API (pode ser um "Hello, World!" gráfico – renderizar um triângulo na tela);
Um exemplo de código de shader suportado pela API;
A descrição de um exemplo de aplicação que usa a API.
Lembre-se de incluir todas as referências consultadas (livros, links de artigos, vídeos, etc.) e identificar todas as pessoas do grupo.

Publique o resultado dessa atividade no blog.

# Resposta

## API Gráfica selecionada / Descrição

OpenGL : 
OpenGL é uma ferramenta que ajuda a criar imagens e gráficos em computadores. Ela é muito útil para fazer jogos e programas que mostram objetos em 3D. Com o OpenGL, é possível fazer isso de forma rápida e com boa qualidade. É possível adicionar movimento, imagens e texturas aos seus gráficos e ver tudo de diferentes ângulos.

A primeira versão do OpenGL foi feita pela Silicon Graphics em 1992. Eles queriam criar uma maneira de desenhar imagens sem depender de um tipo específico de computador. Então, o OpenGL funciona da mesma forma em diferentes sistemas operacionais. Ou seja, é possível desenhar um ponto na tela usando a mesma função e parâmetros, não importa se está no Windows, Mac ou Linux. O OpenGL é muito utilizado para fazer programas e jogos.
 
Todas as rotinas do OpenGL são implementadas na linguagem C, tornando fácil sua utilização em qualquer programa escrito em C ou C++.

## Como a pipeline é documentada pelos desenvolvedores da API


Muitas funções OpenGL são usadas especificamente para desenhar objetos como pontos, linhas, polígonos e bitmaps. Algumas funções controlam a maneira como parte desse desenho ocorre (como aquelas que permitem suavização ou texturização). Outras funções se preocupam especificamente com a manipulação do framebuffer. Os tópicos nesta seção descrevem como todas as funções OpenGL funcionam juntas para criar o pipeline de processamento do OpenGL. Esta seção também analisa mais detalhadamente os estágios em que os dados são realmente processados e vincula esses estágios às funções OpenGL.

O diagrama a seguir detalha o pipeline de processamento do OpenGL. Para a maior parte do pipeline, você pode ver três setas verticais entre os estágios principais. Essas setas representam vértices e os dois tipos principais de dados que podem ser associados a vértices: valores de cor e coordenadas de textura. Observe também que os vértices são montados em primitivos, depois em fragmentos e, finalmente, em pixels no cofre de quadros. 

![image](https://github.com/fabiosabino20/Mackenzie-Computacao-Visual/assets/84352902/3bca31ac-9d48-4935-8085-e564872cf2f8)

## Linguagens de shading (shaders) suportadas pela API;
OpenGL suporta shaders escritos em OpenGL Shading Language (GLSL). GLSL é uma linguagem de alto nível, baseada em C, projetada especificamente para escrever shaders na pipeline gráfica do OpenGL.

Os primitivos OpenGL podem ter sombreamento simples ou suave. O sombreamento suave, o padrão, faz com que as cores computadas dos vértices sejam interpoladas, pois o primitivo é rasterizado, normalmente atribuindo cores diferentes a cada fragmento de pixel resultante. O sombreamento simples seleciona a cor computada de apenas um vértice e a atribui a todos os fragmentos de pixel gerados pela rasterização de um único primitivo. Em ambos os casos, a cor computada de um vértice é o resultado da iluminação, se a iluminação estiver habilitada ou se for a cor atual no momento em que o vértice foi especificado, se a iluminação estiver desabilitada.

Sombreamento simples e suave são indistinguíveis para pontos. Contando vértices e primitivos de um, começando quando glBegin é emitido, cada segmento de linha de sombreamento plano recebe a cor computada do vértice i + 1, seu segundo vértice. Contando da mesma forma de um, cada polígono de sombreamento plano recebe a cor computada do vértice listado na tabela a seguir. Este é o último vértice a especificar o polígono em todos os casos, exceto polígonos únicos, em que o primeiro vértice especifica a cor de sombreamento plano.

Sombreamento simples e suave são especificados por glShadeModel com modo definido como GL_FLAT e GL_SMOOTH, respectivamente.

## Exemplo de código que demonstra o uso da API
Abaixo, um exemplo simples em C++ usando OpenGL para renderizar um triângulo na tela:

#include <GL/glut.h>

void display() {
    glClear(GL_COLOR_BUFFER_BIT);

    glBegin(GL_TRIANGLES);
    glColor3f(1.0f, 0.0f, 0.0f);
    glVertex2f(0.0f, 1.0f);
    glColor3f(0.0f, 1.0f, 0.0f);
    glVertex2f(-1.0f, -1.0f);
    glColor3f(0.0f, 0.0f, 1.0f);
    glVertex2f(1.0f, -1.0f);
    glEnd();

    glFlush();
}

int main(int argc, char** argv) {
    glutInit(&argc, argv);
    glutCreateWindow("OpenGL Triângulo");
    glutDisplayFunc(display);
    glutMainLoop();
    return 0;
}

## Exemplo de código de shader suportado pela API
Abaixo, um exemplo de shader de vértice em GLSL que apenas passa a posição do vértice para o próximo estágio da pipeline:

#version 330 core

layout (location = 0) in vec3 aPos;

void main() {
    gl_Position = vec4(aPos, 1.0);
}

## Descrição de um exemplo de aplicação que usa a API

Um exemplo de aplicação que usa OpenGL seria um jogo 3D. O OpenGL pode ser usado para renderizar modelos 3D, texturas, efeitos de luz e sombra, bem como interagir com dispositivos de entrada para controlar personagens ou câmeras.

## Bibliografia


- https://learn.microsoft.com/pt-br/windows/win32/opengl/opengl

- https://www.khronos.org/opengl/

- https://ic.ufal.br/professor/thales/OpenGL.pdf

- https://www.inf.ufsc.br/~aldo.vw/grafica/opengl.html