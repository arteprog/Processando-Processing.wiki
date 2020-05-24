
#### Nome
### keyPressed()

#### Exemplos

```pde
// Clique na imagem para lhe dar foco
// e pressione qualquer tecla
 
int value = 0; 
 
void draw() { 
  fill(value); 
  rect(25, 25, 50, 50); 
} 
 
void keyPressed() 
{ 
  if(value == 0) { 
    value = 255; 
  } else { 
    value = 0; 
  } 
} 
```

#### Descrição
A função**keyPressed() ** é
chamada cada vez que uma tecla é pressionada. Como regra geral,
nada deve ser desenhado no escopo do bloco de**keyPressed().**

#### Sintaxe
```pde
void keyPressed() { 
  <font color="#996600">comandos</font>
}
            ```

#### Retorno

	
Nenhum

#### Utilização

	
Web & Applicações

#### Relacionado
[keyPressed ](keyPressed.md)[key ](key.md)[keyCode](keyCode.md)[keyReleased() ](keyReleased_.md)
