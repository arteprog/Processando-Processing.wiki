
#### Nome
### point()

#### Exemplos

```pde
point(30, 20); 
point(85, 20); 
point(85, 75); 
point(30, 75); 
```

```pde
size(100, 100, P3D); 
point(30, 20, -50); 
point(85, 20, -50); 
point(85, 75, -50); 
point(30, 75, -50); 
```

#### Descrição
Desenha um ponto na janela de
visualização de dimensão de um píxel. O
primeiro parâmetro é o valor da coordenada horizontal do
ponto, o segundo o valor da vertical, e o terceiro, opcional, o valor
da profundidade.  Para desenhar esta forma em 3D através da
utilização do parâmetro**z**,
requer-se que o parâmetro P3D ou OPENGL tenha sido repassado
à função size(), que configura a janela de
visualização, como ilustrado no exemplo acima.

#### Sintaxe
```pde
point(<font color="#996600">x</font>, <font color="#996600">y</font>); 
point(<font color="#996600">x</font>, <font color="#996600">y</font>, <font color="#996600">z</font>); 
```
Parâmetros
x
int ou float: coordenada-x do ponto
y
int ou float: coordenada-y do ponto
z
int ou float: coordenada-z do ponto

#### Retorno

	
Nenhum

#### Utilização

	
Web & Applicações

#### Relacionado
[beginShape()](beginShape_.md)
