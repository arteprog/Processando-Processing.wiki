
#### Nome
### cos()

#### Exemplos

```pde
float a = 0.0; 
float inc = TWO_PI/25.0; 
for(int i=0; i<25; i++) { 
  line(i*4, 50, i*4, 50+cos(a)*40.0); 
  a = a + inc; 
} 
```

#### Descrição
Calcula o coseno de um ângulo. Esta função espera que os valores do parâmetro**angulo** correspondam a valores em radianos (valores entre 0 e 2*PI). Valores são retornados no intervalo entre -1.0 e 1.0.

#### Sintaxe
```pde
cos(<font color="#996600">angulo</font>)
```
Parâmetros
angulo
float: um ângulo em radianos<description>
</description>

#### Retorno

	
float

#### Utilização

	
Web & Applicações

#### Relacionado
[sin()](sin_.md)[tan()](tan_.md)
