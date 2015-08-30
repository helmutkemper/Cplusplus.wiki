Restaure o seu modem
--------------------

Você tem um modem SIM900, passou algum comando estranho e agora ele não está mais funcionando.

**Existem três opções principais:**

1. Os pinos Tx e Rx estão invertidos;

2. O modem está em baixo consumo e a porta serial está desligada;

3. A velocidade da porta está errada.

**Solução:**

1. Esta é a mais simples de todas, simplesmente inverta os pinos. E lembre-se, pode haver mau contato;

2. Você passou o comando "AT+CSCLK=1" e colocou o modem em repouso. Basta você procurar pelo pino DTR e colocar ele em LOW, depois, usa o comando "AT+CSCLK=0" e tira o modem do baixo consumo;

3. Se você tiver um Arduino a mão, você deve usar o código abaixo com o modem ligado na porta serial 2. Quando ele terminar de ser executado, o modem estará transmitindo a 115200bps.

```
long baud[] = { 1200, 2400, 4800, 9600, 19200, 38400, 57600, 115200, 0 };
int i = 0;
void setup() {
  Serial.begin ( 115200 );
}
void loop() {
  Serial2.begin ( baud[ i ] );
  Serial.println ( baud[ i ] );
  Serial2.write ( "AT+IPR=115200\r\n" );
  delay ( 5000 );
  i++;  
  if ( baud[ i ] == 0 )
  {
    Serial.write ("fim!");
    while(true);
  }
}
```

# Explicação do terceiro problema

Segundo o fabricante, o modem aceita trabalhar nas velocidades 1200, 2400, 4800, 9600, 19200, 38400, 57600 e 115200. Tudo o que o código faz é enviar o comando "AT+IPR=115200" e colocar o modem para trabalhar a 115200bps.
