
#### Nome
### texture()

#### Exemplos
```pde
noStroke(); 
PImage a = loadImage("arch.jpg"); 
beginShape(); 
texture(a); 
vertex(10, 20, 0, 0); 
vertex(80, 5, 100, 0); 
vertex(95, 90, 100, 100); 
vertex(40, 95, 0, 100); 
endShape(); 
```

#### Descrição

	
Sets a texture to be applied to vertex points. The**texture()** function must be called between**beginShape()** and**endShape()** and before any calls to**vertex()**.

#### Sintaxe
```pde
texture(<font color="#996600">img</font>); 
```
Parâmetros
img
PImage: the texture to apply

#### Retorno

	
Nenhum

#### Utilização

	
Application & Web

#### Relacionado

[textureMode()](textureMode_.md)
[beginShape()](beginShape_.md)
[endShape()](endShape_.md)
[vertex()](vertex_.md)
