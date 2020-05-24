
#### Nome
### else

#### Exemplos

```pde
for(int i = 5; i < 95; i += 5) { 
  if(i < 35) { 
    line( 30, i, 80, i ); 
  } else { 
    line( 20, i, 90, i ); 
  } 
} 
```

```pde
for(int i = 5; i < 95; i += 5) { 
  if(i < 35) { 
    line( 30, i, 80, i ); 
  } else if (i < 65) { 
    line( 20, i, 90, i ); 
  } else { 
    line( 0, i, 100, i ); 
  } 
} 
```

#### Descrição
Estende a estrutura de controle**if()**,
permitindo a execução do programa escolher entre dois ou
mais blocos de código.  Especifica um bloco de
código a ser executado nos casos em que a expressão no**if()** for falsa.

#### Sintaxe
```pde
if(<font color="#996600">expressão</font>) { 
  <font color="#996600">comandos</font> 
} else { 
  <font color="#996600">comandos</font> 
} 

if(<font color="#996600">expressão</font>) { 
  <font color="#996600">comandos</font> 
} else if(<font color="#996600">expressão</font>) { 
  <font color="#996600">comandos</font> 
} else { 
  <font color="#996600">comandos</font> 
}
```
Parâmetros
expressão
qualquer expressão que possa ser avaliada como verdadeira ou falsa
comandos
um ou mais comandos a executar

#### Utilização


Web & Applicações

#### Relacionado

[if()](if_.md)
