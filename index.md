------------------------------------------- ---------------------------------------------
  [ () ](parentheses.md)                    parênteses
  [ ,  ](comma.md)                          operador vírgula
  [](multilinecomment.md)[ .  ](dot.md)   operador ponto
  [/\* \*/](multilinecomment.md)            comentário multi-linha
  [/\*\* \*/](doccomment.md)                comentário documental
  [ // ](comment.md)                        comentário linha única
  [ ;  ](semicolon.md)                      operador ponto e vírgula
  [ = ](assign.md)                          atribuição
  [ \[\] ](arrayaccess.md)                  acesso a vetor
  [class](class.md)                         classe
  [delay()](delay_.md)                      atraso
  [draw()](draw_.md)                        desenhar
  [extends](extends.md)                     [estende]{style="color: rgb(153, 153, 0);"}
  [false](false.md)                         falso
  [implements](implements.md)               implementa
  [loop()](loop_.md)                        ativar redesenho
  [new](new.md)                             alocar objeto
  [noLoop()](noLoop_.md)                    desativar redesenho
  [redraw()](redraw_.md)                    redesenhar
  [return](return.md)                       retornar
  [setup()](setup_.md)                      configurar
  [size()](size_.md)                        tamanho da tela
  [this](this.md)                           this
  [true](true.md)                           verdadeiro
  [void](void.md)                           sem retorno
  [ {} ](curlybraces.md)                    chaves

------------------------------------------- ---------------------------------------------


AMBIENTE

-------------------------------- -----------------------
  [cursor()](cursor_.md)         configurar cursor
  [frameCount](frameCount.md)    número de quadros
  [framerate](framerate.md)      taxa de troca
  [framerate()](framerate_.md)   definir taxa de troca
  [height](height.md)            altura da tela
  [noCursor()](noCursor_.md)     esconder cursor
  [screen](screen.md)            tela
  [width](width.md)              largura da tela
-------------------------------- -----------------------

DADOS

-------------------------------- -------------------------------------------------------
  *Primitivos*                     
  [boolean](boolean.md)          booleano
  [byte](byte.md)                byte
  [char](char.md)                caracter
  [color](color.md)              cor
  [float](float.md)              flutante
  [int](int.md)                  inteiro
                                   
  *Compostos*                      
  [Array](Array.md)              vetor / array
  [Object](Object.md)            objeto
  [String](String.md)            cadeia de caracteres
                                   
  *Conversão*                      
  [binary()](binary_.md)         
  [boolean()](boolean_.md)       para booleano
  [byte()](byte_.md)             para byte
  [char()](char_.md)             para caracter
  [float()](float_.md)           para float
  [hex()](hex_.md)               
  [int()](int_.md)               para inteiro
  [str()](str_.md)               para string
  [unbinary()](unbinary_.md)     para int de string binário
  [unhex()](unhex_.md)           para int de string  hexa
                                   
  *Funções String *                
  [join()](join_.md)             unir strings
  [nf()](nf_.md)                 números em strings
  [nfc()](nfc_.md)\              números em strings 
  [nfp()](nfp_.md)               números em strings +-
  [nfs()](nfs_.md)               números em strings
  [split()](split_.md)           separar Strings
  [trim()](trim_.md)             ajustar string
                                   
  *Funções Array*                  
  [append()](append_.md)\        [anexar em array]{style="color: rgb(153, 153, 0);"}
  [arraycopy()](arraycopy_.md)   [copiar array]{style="color: rgb(153, 153, 0);"}
  [concat()](concat_.md)         [concatenar arrays]{style="color: rgb(153, 153, 0);"}
  [contract()](contract_.md)     contrair array
  [expand()](expand_.md)         expandir array
  [reverse()](reverse_.md)       inverter array
  [shorten()](shorten_.md)       encurtar array
  [sort()](sort_.md)             oredenar array
  [splice()](splice_.md)         separar string
  [subset()](subset_.md)         extrair string
-------------------------------- -------------------------------------------------------

CONTROLE 
-------------------------------------- --------------------------------------------
  *Operadores Relacionais*               
  [ != ](inequality.md)                diferente
  [ &gt; ](greaterthan.md)             maior
  [ &gt;= ](greaterthanorequalto.md)   maior ou igual
  [ &lt; ](lessthan.md)                menor
  [ &lt;= ](lessthanorequalto.md)      menor ou igual
  [ == ](equality.md)                  igual
                                         
  *Iteração*                             
  [for()](for_.md)                     repita ... enquanto ...
  [while()](while_.md)                 enquanto
                                         
  *Condicionais*                         
  [?:](conditional_.md)\               se então senão
  [break](break.md)                    break
  [case](case.md)                      case
  [default](default.md)                default
  [else](else.md)                      senão
  [if()](if_.md)                       se / condicional
  [switch()](switch_.md)               [switch]{style="color: rgb(153, 153, 0);"}
                                         
  *Operadores Lógicos*                   
  [  !  ](logicalNOT.md)               NÃO lógico 
  [ &&  ](logicalAND.md)               E lógico 
  [  ||  ](logicalOR.md)               OU lógico 
-------------------------------------- --------------------------------------------

 FORMA 
------------------------------------------ -------------------------
  *Primitivas 2D*                            
  [arc()](arc_.md)                         arco
  [ellipse()](ellipse_.md)                 elipse
  [line()](line_.md)                       segmento de linha
  [point()](point_.md)                     ponto
  [quad()](quad_.md)                       quadrilátero
  [rect()](rect_.md)                       retângulo
  [triangle()](triangle_.md)               triângulo
                                             
  *Curvas*                                   
  [bezier()](bezier_.md)                   curva bezier
  [bezierDetail()](bezierDetail_.md)       nível de detalhe Bezier
  [bezierPoint()](bezierPoint_.md)         avaliar ponto em Bezier
  [bezierTangent()](bezierTangent_.md)     calcular tangente
  [curve()](curve_.md)                     curva
  [curveDetail()](curveDetail_.md)\        nível de detalhe
  [curvePoint()](curvePoint_.md)           interpolar ponto
  [curveTightness()](curveTightness_.md)   calcular tensão
                                             
  *Primitivas 3D*                            
  [box()](box_.md)                         paralelepípedo
  [sphere()](sphere_.md)                   esfera
  [sphereDetail()](sphereDetail_.md)       detalhe de esfera
                                              
  *Atributos*                                on
  [ellipseMode()](ellipseMode_.md)         modo elipse
  [noSmooth()](noSmooth_.md)               desativar alisamento
  [rectMode()](rectMode_.md)               modo retângulo
  [smooth()](smooth_.md)                   com alisamento
  [strokeCap()](strokeCap_.md)             final do traço
  [strokeJoin()](strokeJoin_.md)           junção de traço
  [strokeWeight()](strokeWeight_.md)       espessura do traço
                                             
  *Vértice*                                  
  [beginShape()](beginShape_.md)           iniciar forma
  [bezierVertex()](bezierVertex_.md)       vértice bezier
  [curveVertex()](curveVertex_.md)         vértice em curva
  [endShape()](endShape_.md)               concluir forma
  [texture()](texture_.md)                 mapear textura
  [textureMode()](textureMode_.md)         configurar mapeamento
  [vertex()](vertex_.md)                   definir vértice\
------------------------------------------ -------------------------

 ENTRADA 
---------------------------------------- ---------------------------
  *Mouse*                                  
  [mouseButton](mouseButton.md)          botão do mouse
  [mouseDragged()](mouseDragged_.md)     ao arrastar  mouse
  [mouseMoved()](mouseMoved_.md)         ao mover mouse
  [mousePressed](mousePressed.md)        mouse pressionado
  [mousePressed()](mousePressed_.md)     ao pressionar botão
  [mouseReleased()](mouseReleased_.md)   ao soltar  botão
  [mouseX](mouseX.md)                    posição X atual 
  [mouseY](mouseY.md)                    posição Y atual 
  [pmouseX](pmouseX.md)                  posição X anterior 
  [pmouseY](pmouseY.md)                  posição X anterior 
                                           
  *Teclado*                                
  [key](key.md)                          tecla
  [keyCode](keyCode.md)                  código da tecla
  [keyPressed](keyPressed.md)            tecla pressionada
  [keyPressed()](keyPressed_.md)         ao pressionar tecla
  [keyReleased()](keyReleased_.md)       ao soltar tecla
                                           
  *Hora & Data*                            
  [day()](day_.md)                       dia
  [hour()](hour_.md)                     hora
  [millis()](millis_.md)                 tempo de sessão 
  [minute()](minute_.md)                 minuto
  [month()](month_.md)                   mês
  [second()](second_.md)                 segundo
  [year()](year_.md)                     ano
                                           
  *Arquivos*                               
  [loadBytes()](loadBytes_.md)           carregar Bytes
  [loadStrings()](loadStrings_.md)       carregar Strings
  [open()](open_.md)                     abrir arquivo ou processo
  [openStream()](openStream_.md)\        abrir stream
                                           
  *Web*                                    
  [link()](link_.md)                     configurar link
  [param()](param_.md)                   extrair param
  [status()](status_.md)                 mostrar mensagem
---------------------------------------- ---------------------------

 SAÍDA 

  *Área de Texto da IDE*               
  [print()](print_.md)               escrever no console
  [println()](println_.md)           escrever linha
                                       
  *Imagens*                            
  [save()](save_.md)                 salvar imagem
  [saveFrame()](saveFrame_.md)       salvar seq. de quadros
                                       
  *Arquivos*                           
  [saveBytes()](saveBytes_.md)       salvar [bytes]{style="font-style: italic;"}
  [saveStrings()](saveStrings_.md)   salvar [strings]{style="font-style: italic;"}

------------------------------------ -----------------------------------------------

TRANSFORMAÇÃO 
------------------------------------------ --------------------------------------------------------
  [applyMatrix()](applyMatrix_.md)         aplique matriz
  [modelX()](modelX_.md)                   retornar modelo x
  [modelY()](modelY_.md)                   retornar modelo y
  [modelZ()](modelZ_.md)                   retornar modelo z
  [popMatrix()](popMatrix_.md)             inserir matriz da pilha
  [pushMatrix()](pushMatrix_.md)           retirar matriz da pilha
  [resetMatrix()](resetMatrix_.md)         [inicializar matriz]{style="color: rgb(153, 153, 0);"}
  [rotat](rotate_.md)[e()](rotate_.md)   rotacionar
  [rotateX()](rotateX_.md)\                rotacionar em x
  [rotateY()](rotateY_.md)                 rotacionar em y
  [rotateZ()](rotateZ_.md)                 rotacionar em z
  [scale()](scale_.md)                     mudar escala
  [translate()](translate_.md)             translacionar
------------------------------------------ --------------------------------------------------------

 
---------------------------------------------------------------------------------- ---------------------------
  [Luzes]{style="color: rgb(102, 102, 0);"}                                          

  [ambientLight()](ambientLight_.md) \                                             configurar luz ambiente

  [[directionalLight()](directionalLight_.md)]{style="color: rgb(102, 102, 0);"}   configurar luz dicecional

  [emissive()](emissive_.md)                                                       emissividade

  [[lightFalloff()](lightFalloff_.md) ]{style="color: rgb(102, 102, 0);"}          configurar  decaimento

  []{style="color: rgb(102, 102, 0);"}[lightSpecular()](lightSpecular_.md)         configurar luz especular

  [[lights()](lights_.md) ]{style="color: rgb(102, 102, 0);"}                      luzes

  [[normal()](normal_.md) ]{style="color: rgb(102, 102, 0);"}                      configurar vetor normal

  [[pointLight()](pointLight_.md) ]{style="color: rgb(102, 102, 0);"}              ponto de luz

  []{style="color: rgb(102, 102, 0);"}[spotLight()](spotLight_.md)                 luz spot

​                                                                                     

  [[Câmera]{style="font-style: italic;"}\                                            
  ]{style="color: rgb(102, 102, 0);"}                                                

  [beginCamera()](beginCamera_.md)                                                 iniciar camera

  [[camera()](camera_.md) ]{style="color: rgb(102, 102, 0);"}                      câmera

  [[endCamera()](endCamera_.md) ]{style="color: rgb(102, 102, 0);"}                terminar câmera

  [[frustum()](frustum_.md) ]{style="color: rgb(102, 102, 0);"}                    definir volume

  [[ortho()](ortho_.md) ]{style="color: rgb(102, 102, 0);"}                        projeção ortográfica

  [[perspective()](perspective_.md) ]{style="color: rgb(102, 102, 0);"}            projeção perspectiva

  [[printCamera()](printCamera_.md) ]{style="color: rgb(102, 102, 0);"}            imprimir câmera

  []{style="color: rgb(102, 102, 0);"}[printProjection()](printProjection_.md)     imprimir projeção
---------------------------------------------------------------------------------- ---------------------------


---------------------------------- -------------------
  *Cenário*                          
  [background()](background_.md)   fundo
  [colorMode()](colorMode_.md)     modelo de cor 
  [fill()](fill_.md)               preenchimento
  [noFill()](noFill_.md)           sem preenchimento
  [noStroke()](noStroke_.md)       desativar  traço
  [stroke()](stroke_.md)           ativar traço
                                     
  *Criação & Consulta*               
  [alpha()](alpha_.md)             coeficeinte alfa 
  [blue()](blue_.md)               azul
  [brightness()](brightness_.md)   brilho
  [color()](color_.md)             cor
  [green()](green_.md)             verde
  [hue()](hue_.md)                 matiz
  [red()](red_.md)                 vermelho
  [saturation()](saturation_.md)   saturação\
---------------------------------- -------------------

\
\
 \
\
[
IMAGEM]{style="color: rgb(102, 102, 0);"}[]{style="color: rgb(102, 102, 0);"}\
\
-------------------------------------- ------------------------
  [PImage](PImage.md)                  tipo PImage
                                         
  *Carregar & Visualizar*                
  [image()](image_.md)                 visualização de imagem
  [imageMode()](imageMode_.md)         modo de  visualização
  [loadImage()](loadImage_.md)         carregar imagem
  [noTint()](noTint_.md)               desativar tingimento
  [tint()](tint_.md)                   ativar  tingimento
                                          
  *Pixels*                               
  [blend()](blend_.md)                 misturar
  [copy()](copy_.md)                   copiar
  [filter()](filter_.md)               filtrar
  [get()](get_.md)                     consultar e extrair
  [loadPixels()](loadPixels_.md)       carregar píxels
  [pixels\[\]](pixels.md)              array de pixels
  [set()](set_.md)                     definir pixels
  [updatePixels()](updatePixels_.md)   atualizar pixels
-------------------------------------- ------------------------


TIPOGRAFIA] 

------------------------------------ --------------------------
  [PFont](PFont.md)                  tipo PFont
                                       
  *Carregar & Visuaizar*               
  [createFont()](createFont_.md)     criar Fonte
  [loadFont()](loadFont_.md)         carregar Fonte
  [text()](text_.md)                 texto
  [textFont()](textFont_.md)         fonte do texto
                                       
  *Atributos*                          
  [textAscent()](textAscent_.md)     medida linha base topo
  [textAlign()](textAlign_.md)       alinhamento 
  [textDescent()](textDescent_.md)   medida linha base base
  [textLeading()](textLeading_.md)   definir espaçmento
  [textMode()](textMode_.md)         definir modo
  [textSize()](textSize_.md)         definir tamanho da fonte
  [textWidth()](textWidth_.md)       definir largura
------------------------------------ --------------------------

 MATEMÁTICA 
------------------------------------ ---------------------------------------
  *Operadores*                         [\
                                       ]{style="color: rgb(102, 102, 0);"}

  [ % ](modulo.md)                   resto / módulo

  [ \* ](multiply.md)                multiplicação

  [ + ](addition.md)                 adição

  [ ++ ](increment.md)               incremento

  [ += ](addassign.md)               soma e atribuição

  [  -  ](minus.md)                  subtração

  [  --  ](decrement.md)             decremento

  [  -=  ](subtractassign.md)        subtração e atribuição

  [  /  ](divide.md)                 divisão

​                                       

  *Operadores de bit*                  

  [&  ](bitwiseAND.md)               E de bit

  [&lt;&lt;](leftshift.md)           deslocamento à esquerda

  [&gt;&gt; ](rightshift.md)         deslocamento à direita

  [|](bitwiseOR.md)                  Ou de bit

                                        

  *Cálculo*                            []{style="color: rgb(102, 102, 0);"}\

  [abs()](abs_.md)                   valor absoluto

  [ceil()](ceil_.md)                 arredondar para cima

  [constrain()](constrain_.md)       restrição

  [dist()](dist_.md)                 distância

  [floor()](floor_.md)               arredondar para baixo

  [lerp()](lerp_.md)                 interpolar

  [log()](log_.md)                   logaritmo neperiano

  [mag()](mag_.md)                   tamnho vetor

  [max()](max_.md)                   máximo

  [min()](min_.md)                   mínimo

  [pow()](pow_.md)                   potência

  [round()](round_.md)               arredondamento

  [sq()](sq_.md)                     quadrado

  [sqrt()](sqrt_.md)                 raiz quadrada

                                       

  *Trigonometria*                      []{style="color: rgb(102, 102, 0);"}\

  [acos()](acos_.md)                 arco coseno

  [asin()](asin_.md)                 arco seno

  [atan()](atan_.md)                 arco tangente

  [atan2()](atan2_.md)               arco tangente

  [cos()](cos_.md)                   coseno

  [degrees()](degrees_.md)           grau

  [radians()](radians_.md)           radiano

  [sin()](sin_.md)                   seno

  [tan()](tan_.md)                   tangente

                                        

  *Random*                             

  [noise()](noise_.md)\              ruído de Perlin

  [noiseDetail()](noiseDetail_.md)   detalhe em Perlin

  [noiseSeed()](noiseSeed_.md)       semente para Perlin

  [random()](random_.md)             valor pseudo-randômico

  [randomSeed()](randomSeed_.md)     semente para randômico
------------------------------------ ---------------------------------------

CONSTANTES
-------------------------- --------------------
  [HALF\_PI](HALF_PI.md)   PI/2 = 1.57079...
  [PI](PI.md)              PI = 3.14159...
  [TWO\_PI](TWO_PI.md)     2\*PI = 6.28318...
-------------------------- --------------------


-------------------------------- --------------


