
#### Nome
### image()

#### Exemplos

```pde
PImage b; 
// Imagems precisam estar no diretório "data" para carregar corretamente
b = loadImage("laDefense.jpg"); 
image(b, 0, 0); 
```

```pde
PImage b; 
// Imagems precisam estar no diretório "data" para carregar corretamente
b = loadImage("laDefense.jpg"); 
image(b, 0, 0); 
image(b, 0, 0, width/2, height/2); 
```

#### Descrição
Visualiza imagens na tela. A imagem precisam estar
no diretório "data" do esboço para carregar corretamente.
Selecione "Add file ..."(n.t. Adicione arquivo)  no menu "Sketch"
(n.t. Esboço, Rascunho) para adicionar a imagem. Atualmente,
Processing trabalha como imagens no formato GIF, JPEG e Targa. A cor de
duma imagem pode ser modificada através da função**tint()**, e no caso de uma imgem GIF apresentar transparência, esta será mantida. O parâmetro**img **especifica a imagem a visualizar e os parâmentros**x** e**y **definem
a localização da imagem relativa ao seu canto superior
esquerdo. A imagem é visualizada em seu tamanho original,
 exceto quando os parâmetros**largura** e**altura** especificam um tamanho diferente.  A função**imageMode() ** altera a maneira com que os parâmetros trabalham.** **Uma chamada a**imageMode(CORNERS)** alterará os parâmetros altura e largura de modo a definir os valores x e y do canto oposto da imagem.

#### Sintaxe
```pde
image(<font color="#996600">img</font>, <font color="#996600">x</font>, <font color="#996600">y</font>)
image(<font color="#996600">img</font>, <font color="#996600">x</font>, <font color="#996600">y</font>, <font color="#996600">largura</font>, <font color="#996600">altura</font>)
```
Parâmetros
img
PImage: a imagem a visualizar
x
int ou float: coordenada-x da imagem
y
int ou float: coordenada-y da imagem
width
int ou float: largura de
visualização da imagem ou coordenada x do canto inferior
direito (dependendo do modo de visualização)
height
int ou float: altura de
visualização da imagem ou coordenada-y do canto inferior
direito (dependendo do modo de visualização)

#### Utilização

	
Web & Applicações

#### Relacionado
[loadImage() ](loadImage_.md)[PImage  ](PImage.md)[imageMode()](imageMode_.md)[tint() ](tint_.md)[background() ](background_.md)[alpha()](alpha_.md)
