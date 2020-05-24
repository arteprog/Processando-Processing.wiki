
#### Nome
### curveVertex()

#### Exemplos

```pde
beginShape(LINE_STRIP); 
curveVertex(84,  91); 
curveVertex(84,  91); 
curveVertex(68,  19); 
curveVertex(21,  17); 
curveVertex(32, 100); 
curveVertex(32, 100); 
endShape(); 
```

#### Descrição
Especifica as coordenadas de vértices para curvas. Esta função só pode ser chamada entre**beginShape()** e**endShape()** e pode ser utilizada apenas para desenhar os
tipos  POLYGON, LINE_LOOP, e LINE_STRIP. O uso da versão 3D
requer a renderização com P3D ou OPENGL (ver a
referência ao Ambiente para mais informações).

#### Sintaxe
```pde
curveVertex(<font color="#996600">x</font>, <font color="#996600">y</font>) 
curveVertex(<font color="#996600">x</font>, <font color="#996600">y</font>, <font color="#996600">z</font>)
```
Parâmetros
x
float ou int: A coordenada-x do vértice
y
float ou int: A coordenada-y do vértice
z
float ou int: A coordenada-z do vértice

#### Retorno

	
Nenhum

#### Utilização

	
Application & Web

#### Relacionado
[curve()](curve_.md)[beginShape()](beginShape_.md)[endShape()](endShape_.md)[vertex()](vertex_.md)[bezierVertex()](bezierVertex_.md)
