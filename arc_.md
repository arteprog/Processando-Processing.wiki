
#### Nome
### arc()

#### Exemplos

```pde
arc(50, 55, 50, 50, 0, PI/2); 
noFill(); 
arc(50, 55, 60, 60, PI/2, PI); 
arc(50, 55, 70, 70, PI, TWO_PI-PI/2); 
arc(50, 55, 80, 80, TWO_PI-PI/2, TWO_PI); 
```

#### Descrição
Desenha um arco na janela de
visualização. Arcos são desenhados ao longo da
borda de uma elipse definida pelos parâmentros**x**,**y**,**width** e**height**. A origem da respectiva elipse pode ser modificada através da função**ellipseMode()**. Os parâmetros**start** e**stop** especificam os ângulos em radianos a desenhar o arco.** **

#### Sintaxe
```pde
ellipse(<font color="#996600">x</font>, <font color="#996600">y</font>, <font color="#996600">width</font>, <font color="#996600">height</font>, <font color="#996600">start</font>, <font color="#996600">stop</font>)
```
Parâmetros
x
int ou float: coordenada-x da elipse que define o arco
y
int ou float: coordenada-y  da elipse que define o arco
width
int ou float: largura  da elipse que define o arco
height
int ou float: altura da elipse que define o arco
start
int ou float: ângulo onde iniciar o arco, especificado em radianos
stop
int ou float: ângulo onde terminar o arco, especificado em radianos

#### Retorno

	
Nenhum

#### Utilização

	
Web & Applicações

#### Relacionado
[ellipseMode()](ellipseMode_.md)[ellipse()](ellipse_.md)
