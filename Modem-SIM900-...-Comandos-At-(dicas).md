**(ainda estou escrevendo)**

Link: http://www.espruino.com/datasheets/SIM900_AT.pdf

### Respostas


Antes de começar a usar o modem, entenda algumas respostas enviadas pelo modem ao uC. Elas são importantes para um bom entendimento.

**Power-on:** Assim que o modem liga, independente da sua configuração de velocidade, o modem envia a sequência em hexadecimal a uma velocidade de 115200bps indicando que ligou. Nesse ponto, vale salientar que a minha experiência prática é diferente do que diz o manual. Na dúvida, faça o teste.

```
Manual: 0x0049494949FFFFFFFF
Meu código: 0x49494949FEFEFEFE
```

**Call Reay:** Por algum motivo, o firmware dos modens que eu tenho, só retorna a string **Call Ready** quando o modem está configurado para 115200bps, velocidade máxima do modem, e indica quando o mesmo está pronto para o uso após um power up.

```
Call Ready\r\n
```

**OK:** É o retorno padrão para a maioria dos comandos e você tem a obrigação de esperar receber o ok antes de enviar o próximo comando.

```
OK\r\n
```

**Error:** São as indicações padrão de erro após algum comando. A primeira opção é padrão para quando o modem não entende o formato de um comando enviado.

```
ERROR\r\n
+CME ERROR\r\n
```

**Pronto para envio:** Indica que o modem está pronto para receber o texto de um SMS ou os dados na conexão a internet.

```
>(espaço)
```

**Normal Power Down:** Quando o modem está configurado para 115200, no caso dos meus modens, ele retorna a string sempre que o modem desliga. Perceba que ao contrário do que o manual fala, a string é precedida de **\r\n**

```
\r\nNORMAL POWER DOWN\r\n
```

### Procedimentos

**Indicador de novo SMS automático**

```
Rx <- +CMTI: \"SM\",°n
```
O modem acusa o recebimento de um novo SMS de forma automática enviando a string acima, onde **°n** representa o endereço de memória do novo SMS.
Nesse ponto, a grande dica é lembrar o fato do espaço de memória ser finito e se você não apagar os SMS recebidos, você vai deixar de receber até limpar a memória.


**Envio de SMS**

```
Tx -> "AT+CMGF=1\r\n"
Rx <- "OK\r\n"
Tx -> "AT+CMGS=\"TELEFONE\"\r\n"
Rx <- ">(espaço)"
Tx -> "MENSAGEM DE TEXTO" + char(0x1A) **não terminar em \r\n**
Rx <- "OK\r\n"
```

Para o envio de SMS não tem muito o que fazer, basta esperar a resposta do modem antes de enviar o próximo comando e lembrar de terminar o texto com o byte bye, o char(0x1A)


**Ler SMS por ID**

```
Tx -> "AT+CMGF=1\r\n"
Rx <- "OK\r\n"
Tx -> "AT+CMGR=n°\r\n"
Rx <- "OK\r\n"
```

Em seguida, o modem ira processar a requisição e devolver a string contento do SMS.