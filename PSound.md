
#### Nome
### PSound

#### Exemplos

```pde
PSound soundA; 
 
void setup() { 
  soundA = loadSound("clong.wav"); 
  soundA.loop(); 
  framerate(24); 
} 
 
void draw() { 
  println(soundA.time()); 
} 
 
```

#### Descrição
Classe para armazenar e tocar sons no formato .wav.
Métodos
[play()](PSound_play_.md)
Tocar o som uma vez
[loop()](PSound_loop_.md)
Tocar o som continuamente
[noLoop()](PSound_noLoop_.md)
Parar de tocar o som continuamente
[pause()](PSound_pause_.md)
Pausar a reprodução do som em playback
[stop()](PSound_stop_.md)
Parar a reprodução do som em playback
[volume()](PSound_volume_.md)
Ajusta o volume da reprodução do som em playback
[duration()](PSound_duration_.md)
Retorna a duração do som em segundos
[time()](PSound_time_.md)
Retorna o momento atual de reprodução do som em playback
Construtores
```pde
PSound(<font color="#996600">file</font>)
```
Parâmetros
file
String: nome do arquivo de som a carregar

#### Utilização

	
Web & Applicações
