
#### Nome
### saveBytes()

#### Exemplos

```pde
byte[] nums = { 0, 34, 5, 127, 52}; 
 
// agora escreva os byes em um arquivo
saveBytes("numbers.txt", nums); 
```

#### Descrição
Oposta a**loadBytes()**, escreverá um array de bytes em um arquivo. Este arquivo é
salvo na pasta de esboços, a qual pode ser aberta ao
selecionar "Show sketch folder" do  menu  "Sketch".

#### Sintaxe
```pde
saveBytes(<font color="#996600">filename</font>, <font color="#996600">bytes</font>)
```
Parâmetros
filename
nome do arquivo a escrever
bytes
array de bytes a escrever

#### Retorno

	
Nenhum

#### Utilização

	
Application

#### Relacionado
[loadStrings()](loadStrings_.md)[loadBytes() ](loadBytes_.md)[saveStrings()](saveStrings_.md)
