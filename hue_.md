
#### Nome
### hue()

#### Exemplos

```pde
noStroke(); 
colorMode(HSB, 255); 
color c = color(0, 126, 255); 
fill(c); 
rect(15, 20, 35, 60); 
float value = hue(c);  // Atribui 0 a "value"
fill(value); 
rect(50, 20, 35, 60); 
```

#### Descrição
Extrai o valor do matiz de uma cor

#### Sintaxe
```pde
hue(<font color="#996600">cor</font>)
```
Parâmetros
cor
qualquer valor do tipo de dados color

#### Retorno

	
float

#### Utilização

	
Web & Applicações

#### Relacionado
[red() ](red_.md)[green() ](green_.md)[blue() ](blue_.md)[saturation() ](saturation_.md)[brightness() ](brightness_.md)
