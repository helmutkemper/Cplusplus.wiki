## Sobre a classe

Originalmente esta classe foi criada para processar todas as etapas de configuração de um modem baseado em comandos AT e formatar os dados para envio.

Como todo microcontrolador, uC, tem mais memória de código do que de dados, esta classe foi desenvolvida para formatar dados na forma de constantes, **const char*** ou **const unsigned char*** contidas na memória de código e enviar os dados para uma função, tipo porta serial, ou para o buffer de envio, enquanto faz o papel de máquina de estados, controlando os passos necessários para se cumprir uma função.

Por isto, ela é dividida em duas funcionalidades básicas:

 - **Máquina de estados finitos:** é um tipo de laço encarregado de monitorar uma variável e tomar decisões para cada valor possível contido na variável.
 - **Tratamento de texto recebido/enviado:** procura por "coringas" no texto e substitui o valor por outro no envio e captura valores e transfere para variáveis no recebimento.

No nosso caso, a máquina monitora uma função encarregada de receber dados e procura por determinados valores contidos nos dados recebidos para executar o próximo passo.

Como ela foi desenvolvida para comandos AT, imagine a funcionalidade de ler o RTC do modem SIM900.

> **O protocolo do modem diz:** 
> 
> Enviar: **AT+CCLK?\r\n** 
> 
> Receber: **OK\r\n** 


Em seguida, temos que esperar uma resposta do modem, que é assíncrona, ou seja, pode demorar muito para chegar, mas, uma hora o modem irá responder:

> **+CCLK: "09/10/15,19:33:42+00"\r\n**

Parece simples, mas, há alguns pontos simples a serem levados em conta:

 - A porta serial é infinitamente lenta em relação ao uC, independente
da plataforma usada e o código não pode ficar parado esperando o dado chegar por completo;
 - Programar todos os passos necessários pode fazer
um programa ficar desorganizado;
 - Tratar os dados enviados e recebidos pode ser uma grande perda de tempo e requer prática.

Esta classe tem a finalidade de facilitar a sua vida.


## Forma de uso

**Exemplo simples**

    // Você necessita enviar um comando ao modem para pegar a hora do RTC, então, em
    // algum lugar do código tem a constante global abaixo
    const char MODEM_SEND_COMMAND_GET_RTC[] = { "AT+CCLK?\r\n\0" };

    // Segundo o manual do modem, a resposta do modem será: 
    // "+CCLK: \"09/10/15,19:33:42+00\"\r\n"
    // Para capturar a data e a hora, você deve montar a seguinte constante em algum 
    // lugar do código:
    const char MODEM_RECEIVE_RTC[] = { "+CCLK: \"{time},{time}{snum}\0" };

    // A classe vai comparar, sem capturar, os dados recebidos até encontrar os 
    // modificadores de captura abaixo.
    // {time} - Captura data/hora no formato: [0-9]{1,}[:/][0-9]{1,}[:/][0-9]{1,}
    // {snum} - Captura número, formato: [0-9+-]{1,}
    // Em seguida, você deve criar um ponteiro para o início da constante
    const char *pModemReceiveRtc = &MODEM_RECEIVE_RTC[ 0 ];
    
    // Configurando a classe
    // 1° elemento, quantidade máxima de passos necessário para comprir a tarefa + 1;
    // 2° elemento, quantidade máxima de espaços na memória para arquivar dados
    // enviados/recebidos;
    // 3° elemento, quantidade máxima de funções a serem executadas antes do envio
    // dos dados;
    SendToDevice<const char, char, unsigned char, unsigned char> *sd = 
    new SendToDevice<const char, char, unsigned char, unsigned char>( 10, 5, 5 );
    
    // Existe a necessidade de enviar dados pela porta serial, um de cada vez?
    // 1° elemento, ponteiro de função tipo void ( *p ) ( template )
    sd->setSendFunction( &sendFunction );
    
    // O dado a ser enviado não necessita de uma função de envio, mas, necessita de
    // um buffer para ser arquivado enquanto o mesmo não é enviado.
    sd->setSendToDataPointer( &bufferAddress, unsigned int buffer size - 1 );
    sd->setOnBufferFullFunction( &onBufferFullFunction );
    
    // Para todos os comandos a serem enviados, você repetirá os passos abaixo.
    // Uma repetição para cada comando enviado.

    // Limpe a memória da classe
    sd->clear();
    
    // O retorno do modem será +CCLK: "09/10/15,19:33:42+00"\r\n
    // Ou seja: data YY/MM/DD, hora HH:MM:SS e fuso horário {+|-}NN.
    // Nossa constante tem: {time}, {time} e {snum}
    // Na ordem em que aparecem na constante, addr 0, addr 1 e addr 2
    sd->addPointer( 0, &array_char_data[ 0 ] );
    sd->addPointer( 1, &array_char_hora[ 0 ] );
    sd->addPointer( 2, &array_char_fuso_horario[ 0 ] );
    
    // Preparando o buffer de passos
    // Aponta para o comando a ser enviado.
    sd->addTransmitData( 0, &MODEM_SEND_COMMAND_GET_RTC[ 0 ] );
    
    // O modem vai devolver "OK\r\n", mas, este passo não é relevante, então vamos 
    // ignorar ele, apontando 0 para o endereço da função a ser recebida.
    // O dado recebido deve ser usado para esperar por respostas tipo OK\r\n, que
    // devem ser esperadas antes do próximo envio de dados, mas, não são tratados.
    sd->addReceiveData( 0, 0 );

    // O último endereço da pilha deve receber zero para indicar o fim do envio.
    // Isto é obrigatório sempre.
    sd->addTransmitData( 1, 0 );
    sd->addReceiveData( 1, 0 );

    // Dispare o envio
    sd->run();
    
    // Todo uC necessita de um loop infinito para não trevar. Nesse loop, coloque a 
    // função abaixo
    sd->infinityLoop();
    
    // O próximo passo é criar uma função para receber os dados da porta serial, e 
    // dentro dela colocar o código:
    
    void on_serial_event ()
    {
      char dado_serial = Serial.read(); // De a cordo com a sua plataforma.
      if ( sd->testPointer ( &pModemReceiveRtc, &MODEM_RECEIVE_RTC[ 0 ], dado_serial )
       == ( char ) 1 )
      {
        // A resposta do modem foi capturada
      }
    }

### Classe estática vs. dinâmica

No repositório, eu tomei o cuidado de acrescentar as duas versões de classe e você deve escolher qual é a melhor para as necessidades do seu projeto, na prática, se a classe nunca for ser destruída da memória, use a estática, caso contrário, use a dinâmica.

Se necessitar usar mais de uma classe ao mesmo tempo, estenda a classe base e use a nova classe

```
class SendoToModem :public StaticSendToDevice {};
```

Dica de link: http://www.cplusplus.com/doc/tutorial/inheritance/

## Licença de uso


Este repositório tem a finalidade de ajudar programadores de hardware a entenderem melhor programação C++ para as necessidades de hardware, possibilitando a criação de códigos C++ livres de plataforma, onde o mesmo código deve rodar em uma placa Arduino simples e também em um Linux ( x86, x64, ARM ), Mac Os X e [Ru]Windows.

Todos os códigos são distribuídos com o intuito de ajudar, porém, são distribuídos sem garantia de funcionamento ou obrigação de suporte de qualquer tipo de minha parte.

Você é livre para copiar, modificar e distribuir meu código livremente, porém, sempre que fizer algum tipo de alteração deve deixar claro o fato de não ser o meu código original e tem a obrigação de mencionar meu nome como desenvolvedor original.

Helmut Kemper helmut.kemper@gmail.com