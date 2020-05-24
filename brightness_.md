
#### Nome
### brightness()

#### Exemplos

```pde
noStroke(); 
colorMode(HSB, 255); 
color c = color(0, 126, 255); 
fill(c); 
rect(15, 20, 35, 60); 
float value = brightness(c);  // Atribui 255 a "value"
fill(value); 
rect(50, 20, 35, 60); 
```

#### Descrição
Extrai o valor do brilho de uma cor

#### Sintaxe
```pde
brightness(<font color="#996600">cor</font>)
```
Parâmetros
cor
qualquer valor do tipo de dados color

#### Retorno

	
float

#### Utilização

	
Web & Applicações

#### Relacionado
[red() ](red_.md)[green() ](green_.md)[blue() ](blue_.md)[hue() ](hue_.md)[saturation() ](saturation_.md)
