## Roteiro de homologação Self Checkouts Elgin
=================    
Essa documentação é aplicável para toda a linha de self checkouts Elgin. A lista completa de modelos pode ser conferida no link: https://www.elgin.com.br/Produtos/Automacao/terminais-de-autoatendimento. 

Cada item da listagem de hardwares disponíveis pode ser homologado individualmente, de acordo com a necessidade de cada operação.

## Hardwares disponíveis:
* Impressoras térmicas (i8/i9);
* Leitor Ótico 2D (EL250/EL8600);
* Dispositivo de checagem de peso;
* Balança FLV (DP-30 CK);
* Pinpad (PPC930).

### Impressoras térmicas (i8/i9)

Confira todas as informações necessárias no nosso guia de boas práticas para o uso das impressoras Elgin Bematech, no link https://github.com/ElginDeveloperCommunity/Impressoras/wiki/Dicas-para-uso-da-fam%C3%ADlia-de-impressoras-Elgin-(i7-plus,-i8,-i9-e-MP%E2%80%904200)

* Após garantir que os pré-requisitos da documentação de boas práticas foram seguidos, baixe a versão mais atualizada da biblioteca E1_Impressora [aqui](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Bibliotecas);
* A documentação com o detalhamento das funções está [nesse link](https://elgindevelopercommunity.github.io/group___m1.html).
* O exemplo completo uso pode ser encontrado [nesse link](https://github.com/ElginDeveloperCommunity/Impressoras/tree/master/Impressoras%20N%C3%A3o%20Fiscais/Exemplos%20E1_Impressora).

### Leitor Ótico 2D (EL250/EL8600)

Os leitores óticos se comportam como dispositivos UHID, logo, dispensam o uso de bibliotecas. Basta capturar a informação que o dispositivo envia pela porta USB para que ela seja tratada pela Aplicação Comercial. Em nosso font de exemplo ao final da página, demonstramos o uso dessa metodologia.


### *Dispositivo de checagem de peso e Balança FLV (DP-30 CK);

Ambos se comportam da mesma forma do ponto de vista de captura dos dados. Após o envio das informações de configuração, basta capturar a informação que o dispositivo envia pela porta serial para que ela seja tratada pela Aplicação Comercial. Em nosso font de exemplo ao final da página, demonstramos o uso dessa metodologia.

* Baixe a versão mais atualizada da biblioteca E1_Balança [aqui](https://github.com/ElginDeveloperCommunity/Equipamentos/tree/master/Elgin/Balan%C3%A7a/Linha%20Eletronica%20-%20Checkout);
* A documentação com o detalhamento das funções está [nesse link](https://elgindevelopercommunity.github.io/group__g5.html).


### Pinpad (PPC930)

O pinpad obedece a lógica de acionamento com base na biblioteca do fabricante, o que irá variar de acordo com a solução de pagamento adotada. Em nosso font de exemplo ao final da página, demonstramos o uso dessa metodologia.


### Exemplo completo:
=================  
[FontSelfCheckoutElgin_Python](https://github.com/ElginDeveloperCommunity/AutoAtendimento/tree/master/Elgin/Exemplos)


Abraço e até a próxima.