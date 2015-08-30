Caso você não consiga fazer o Bluetooth funcionar, procure pelo pino 'AT Mode' e o coloque em '0' e em seguida ligue o modem. Só então, coloque AT Mode em '1' e para todas as velocidades, passe o comando 'AT+ORGL\r\n\0'.
Uma dica é seguir a antena da placa, ele costuma ser o primeiro pino quando você segue a antena do dispositivo para a placa padrão do mercado.

Caso tenha um Arduino, rode o código abaixo.

```
// AT Mode = 1
int contador = 0;
double velocidade [] = { 1200, 2400, 4800, 9600, 19200, 38400, 57600, 
115200, 230400, 460800, 921600, 1382400, 0 };
while( velocidade[ contador ] != 0) {
  Serial.begin ( velocidade[ contador++ ] );
  Serial.write ( “AT+ORGL\r\n” );
  delay ( 500 );
}
```