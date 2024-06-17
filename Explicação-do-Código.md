# Explicação do Código
### Nessa página está a explicação de toda a codificação do aplicativo
 
## Página inicial
![print1](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20010526.png)
### SizedBox: Coloca uma espaço entre o container de contatos e o do Roteiro
![print2](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011115.png)
### Define a rota de navegação
![print3](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011402.png)
### BoxDecoration: foi usado para colocar uma imagem de fundo no container
![print4](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011402.png)
### BoxFit.cover: Utilizado para cobrir todo espaço do container, SectionCarouselWidget: É um widget que faz um carrossel de itens e int _currentIndex = 0;:  armazena o índice atual do carrossel
![print5]()
### enlargeCenterPage: true: Aumenta a página central, autoPlay: false: Desabilita a reprodução automática, aspectRatio: 16 / 9: Define a proporção da tela, enableInfiniteScroll: true: Habilita a rolagem infinita, viewportFraction: 0.8: Define a fração da viewport que o item deve ocupar, onPageChanged: Atualiza o estado _currentIndex quando a página é alterada, if (item['name'] == 'Tour Privativo do Pelé: O Rei do Futebol') {         Navigator.pushNamed(context, '/roteiropele');       } else {} Checa se o nome é 'Tour Privativo do Pelé: O Rei do Futebol' caso for deve ir para outra pagina, se não for nada acontece
