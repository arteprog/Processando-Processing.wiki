
#### Nome
### month()

#### Exemplos

```pde
void setup() { 
  PFont metaBold; 
  metaBold = loadFont("fonts/Meta-Bold.vlw.gz"); 
  setFont(metaBold, 44); 
  noLoop(); 
} 
 
void draw() { 
  int d = day();    // Values from 1 - 31 
  int m = month();  // Values from 1 - 12 
  int y = year();   // 2003, 2004, 2005, etc. 
  String s = String.valueOf(d); 
  text(s, 10, 28); 
  s = String.valueOf(m); 
  text(s, 10, 56); 
  s = String.valueOf(y); 
  text(s, 10, 84); 
} 
```

#### Descrição
Processing se comunica com o relógio de seu computador. A função**month()** retorna o dia de hoje como um valor entre 1 e 12.

#### Sintaxe
```pde
month()
```

#### Retorno

	
int

#### Utilização

	
Web & Applicações

#### Relacionado
[millis() ](millis_.md)[second()](second_.md)[minute()](minute_.md)[hour()](hour_.md)[day()](day_.md)[month()](month_.md)[year()](year_.md)
