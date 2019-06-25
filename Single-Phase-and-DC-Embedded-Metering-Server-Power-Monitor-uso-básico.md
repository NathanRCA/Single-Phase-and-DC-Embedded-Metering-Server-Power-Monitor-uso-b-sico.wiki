RECOMENDAÇÕES

Antes de explicar o básico é necessário recomendar a documentação oficial do medidor invasivo que pode ser baixada no tópico Key Document no site oficial do produto (http://www.ti.com/tool/TIDM-SERVER-PWR-MON) e é a melhor maneira de entender o funcionamento dele. Todas as referências feitas durante esse texto vão referenciar este documento.

GUI DE CALIBRAÇÃO

  O GUI de calibração é a maneira mais simples de se consultar as medidas em tempo real do medidor, não sendo necessária alguma linha de código para as informações serem apresentadas. Sua comunicação com o computador se dá de maneira serial e para isso é necessário posicionar os jumpers J5 da placa do medidor na posição horizontal, para que a comunicação UART seja habilitada.
  Se caso a recomendação anterior não for feita, mesmo após a alteração do arquivo xml assim como manda a seção 5.2.3 do Key Document a comunicação serial não funcionará.
  Após essas recomendações dos parágrafos anteriores serem feitas e o passo a passo da seção 5.2.3 ser concluído, o GUI de calibração já deverá estar mostrando todas as medidas demonstradas na figura 16 do Key Document.
  As medidas mostradas com a cor vermelha contém imprecisão grande, as amarelas imprecisão média e as verdes imprecisão pequena.
  Para a calibração das medidas, é necessário utilizar a igualdade matemática presente na seção 6.1 onde será obtido um valor percentual. Esse valor deve ser usado junto com o recurso presente do GUI manual calibration para fazer a correção das medidas imprecisas.

CÓDIGO FONTE

  No apêntice A do Key Document existe um tutorial básico de um código exemplo para ser aplicado junto com o medidor e com o IAR embedded workbench. Para entender seu funcionamento é recomendado ler a seção 7 inteira do key document que abordará os protocolos de comunicação serial da placa e a seção 8 pode ser utilizada para consulta.
