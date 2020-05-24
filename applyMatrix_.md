
#### Nome
### applyMatrix()

#### Exemplos

```pde
size(100, 100, P3D); 
noFill(); 
translate(50, 50, 0); 
rotateY(PI/6); 
stroke(153); 
box(35); 
// Determina ângulo de rotação
float ct = cos(PI/9.0); 
float st = sin(PI/9.0);          
//Matriz de rotação em torno do eixo Y
applyMatrix(  ct, 0.0,  st,  0.0, 
             0.0, 1.0, 0.0,  0.0, 
             -st, 0.0,  ct,  0.0, 
             0.0, 0.0, 0.0,  1.0);  
stroke(255); 
box(50); 
```

#### Descrição
Multiplica a matriz corrente por aquela
especificada pelos parâmetros. Isto é bastante lento
porque tentará tentar calculara o inverso da
transformação. Portanto, a evite sempre que
possível. A função equivalente em OpenGL é
glMultMatrix().

#### Sintaxe
```pde
applyMatrix(n00, n01, n02, n03
            n04, n05, n06, n07
            n08, n09, n10, n11
            n12, n13, n14, n15)
```
Parâmetros
n00-n15
float: números que definem a matriz 4x4 a ser multiplicada

#### Retorno

	
Nenhum

#### Utilização

	
Web & Applicações

#### Relacionado
[pushMatrix()](pushMatrix_.md)[popMatrix()](popMatrix_.md)[resetMatrix()](resetMatrix_.md)[printMatrix()](printMatrix_.md)
