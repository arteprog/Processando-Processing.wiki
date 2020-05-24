
#### Nome
### sin()

#### Exemplos

```pde
float a = 0.0; 
float inc = TWO_PI/25.0; 
 
for(int i=0; i<100; i=i+4) { 
  line(i, 50, i, 50+sin(a)*40.0); 
  a = a + inc; 
} 
```

#### Descrição
Calcula o seno de um ângulo. Esta função espera que os valores do parâmetro**angulo** correspondam a valores em radianos (valores entre 0 e 2*PI). Valores são retornados no intervalo entre -1.0 e 1.0.

#### Sintaxe
```pde
sin(<font color="#996600">rad</font>)
```
Parâmetros
rad
float: an angle in radians<description>
</description>

#### Retorno

	
float

#### Utilização

	
Web & Applicações

#### Relacionado
[cos()](cos_.md)[radians()](radians_.md)
