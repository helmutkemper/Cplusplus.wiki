Classes CPlusPlus Wiki
----------------

No século XXI, o Arduino se tornou a grande revolução do acesso a hardware, permitindo que qualquer pessoa pudesse montar pequenos projetos domésticos ou até mesmo grandes projetos de hardware com baixo custo, além da documentação acessível à todos. Porém, toda revolução tem dois lados, e do mesmo modo que o Arduino permitiu um grande acesso a hardware e gerou um monte de documentação em linguagem acessível, ele ajudou todo tipo de pessoa a liberar informação sem qualidade tornando a informação superficial e barata, fazendo com que alguns não entendam o tempo e o trabalho necessário para se adquirir conhecimento de qualidade.

Em paralelo a isto, temos um problema muito mais sério no Brasil, onde a nossa classe dominante e a cultura popular têm pregado a mediocridade, e muitas vezes o aluno não se esforça para superar seus próprios limites e toma suas limitações como leis da natureza, contentando-se apenas em fazer o básico.

Por isto, está Wiki tenta levantar os pontos dominantes para o desenvolvimento de um bom firmware e um bom software, com a esperança de ajudar todos aqueles que conseguirem escapar do analfabetismo funcional e queiram se aventurar neste admirável mundo novo.

## Caia na real com Arduino

Eu tenho visto muitas pessoas falando muito bem do Arduino e outras falando muito mal do Arduino.

No meu ponto de vista, entenda o seguinte:

```
Tudo na vida tem um lado bom e um lado ruim.
Aprenda a transforma o lado ruim em força e siga em frente.
```

### O lado ruim do Arduino

1. É lento, só tem 16MHz;
2. Tem pouca memória;
3. As classes prontas não são eficientes na utilização de memória.

Antes de continuar, entenda o fato de não existir um hardware Arduino, o que existe de verdade é um projeto baseado no uC AVR da Atmel, seguindo os padrões do projeto de nome Arduino. Você deve ter a capacidade de saber a diferença e poder separar as duas coisas.

As três fraquezas citadas acima são suas melhores amigas para se tornar um programador melhor. Aprenda a fazer um código leve, eficiente e com baixo consumo de memória para rodar em um Arduino barato, e você poderá rodar em qualquer plataforma existente no mercado com folga.

Por isto, saia da sua zona de conforto e vá procurar a dificuldade. Ela é sua amiga e te ajuda a transformar fraqueza em força.

Muitos vão falar mal do Arduino e de C/C++, e vão partir para linguagens de programação que são basicamente um framework pronto. Cuidado com isto, antes de partir para esta abordagem, lembre-se de duas regras simples:

Você já tem capacidade de fazer do zero e só está ganhando tempo?
A linguagem escolhida é a melhor para o projeto ou para você? Por exemplo, Python é mais fácil do que C/C++, porém, é 100x mais lento e requer a instalação de uma máquina virtual para rodar.

## Dicas de programação.

### Ponteiros

Quando se trabalha com com C++ para hardware deve-se tomar cuidado no uso excessivo de ponteiros para a inicialização de classes, por isto, a maioria das classes são estáticas. Isto poupa memória e tempo de execução. Porém, se criar os ponteiros, lembre-se de os destruir ao final do uso.

Uma outra coisa muito importante é o fato de você necessitar criar funções externas a classe sempre que uma função específica do hardware for usada.

Na prática, o código fica dividido em camadas, como na orientação a objeto, porém, a sua classe genérica nunca conterá acesso direto ao hardware ou configurações específicas do mesmo. Quando isto for necessário, você deve criar um ponteiro de função e fazer a sua classe genérica chamar uma função externa com esta finalidade, ou usar o modificador "virtual", permitindo a nova classe sobrepor os métodos criados para acesso a hardware.

Por isto é comum em minhas classes haver o uso de ponteiros para funções como no exemplo abaixo.
```
extern "C"
{
  typedef void ( * StatusModem ) ( eEvent );
  typedef void ( * ExternalDataModem ) ( char );
  typedef void ( * Action ) ();
}
```

Caso você não esteja familiarizado com este tipo de construção da linguagem, por favor, pare e estude sobre isto antes de continuar. É de vital importância o entendimento da construção de ponteiros para se trabalhar bem com hardware.

Ao contrário do que diz a lenda sobre ponteiros, eles não são complicados de serem usados e ajudam a poupar tempo de processamento e memória do hardware. Fazendo com que sua compreensão seja de vital importância para qualquer programador de hardware, por isto, pare e pratique o uso de ponteiros até realmente entender o que está fazendo e deixe as lendas de lado.

Lembre-se, você está trabalhando com exatas e não há espaço para lendas ou achismos, ou você sabe, ou você deve estudar mais.

Dica de link: http://www.cplusplus.com/doc/tutorial/other_data_types/

### Templates

Como C++ é uma linguagem fortemente tipada, ela gera um problema estranho na hora de se criar métodos. Para entender melhor, imagine um método feito para receber um dado tipo **char**. Como o método foi feito para receber uma variável tipo **char**, ele não pode receber uma variável do tipo **byte** ou **unsigned char**, que na prática, dariam quase a mesma coisa. Com isto, resta-nos apenas duas opções, escrever um método para cada tipo de variável, o que é trabalhoso e potencialmente arriscado, ou usar **template** antes de compilar a aplicação, o que é mais fácil e seguro, embora eu ache a estética do código meio estranha. Por isto, aprender a trabalhar e criar templates de C++ é de vital importância.

Dica de livro: http://www.amazon.com/Templates-Complete-Guide-David-Vandevoorde/dp/0201734842/ref=sr_1_1?ie=UTF8&qid=1441033434&sr=8-1&keywords=c%2B%2B+templates&pebp=1441033435103&perid=1G2M3FM8XYB9H25A5ZTH

### Classes estáticas vs. dinâmicas

É muito comum em programação, se usar classes com alocação de ponteiros dinâmicos, porém, algumas plataformas de hardware têm espaço de memória reduzido e isto obriga o desenvolvedor de hardwae a saber diferenciar uma da outra e saber em qual caso cada uma se aplica melhor.

A grande dica é, caso a classe vá ser de grande importância para o funcionamento projeto e ela nunca vá ser destruída enquanto o hardware estiver ligado, ela deve ser uma classe estática para poupar memória e ganhar tempo de processamento. Caso a classe vá ser usada em certas situações, e quando não for mais necessária, destruída, a classe deve ser dinâmica. Por isto, este repositório pode apresentar as duas versões de classe.

A grande dica da classe estática é estender ela antes do uso, assim você pode usar a mesma classe várias vezes no mesmo projeto.

Dica de link: http://www.cplusplus.com/doc/tutorial/inheritance/