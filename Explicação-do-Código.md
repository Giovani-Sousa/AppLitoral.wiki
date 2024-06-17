# Explicação do Código
### Nessa página está a explicação de toda a codificação do aplicativo
 
## Página inicial
![print1](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20010526.png)
SizedBox: Coloca uma espaço entre o container de contatos e o do Roteiro
![print2](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011115.png)
Define a rota de navegação
![print3](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011402.png)
BoxDecoration: foi usado para colocar uma imagem de fundo no container
![print4](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20011402.png)
BoxFit.cover: Utilizado para cobrir todo espaço do container, SectionCarouselWidget: É um widget que faz um carrossel de itens e int _currentIndex = 0;:  armazena o índice atual do carrossel
![print5](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20012427.png)
enlargeCenterPage: true: Aumenta a página central, 
autoPlay: false: Desabilita a reprodução automática, 
aspectRatio: 16 / 9: Define a proporção da tela, 
enableInfiniteScroll: true: Habilita a rolagem infinita, 
viewportFraction: 0.8: Define a fração da viewport que o item deve ocupar, 
onPageChanged: Atualiza o estado _currentIndex quando a página é alterada, 
if (item['name'] == 'Tour Privativo do Pelé: O Rei do Futebol') {Navigator.pushNamed(context, '/roteiropele');} else {} Checa se o nome é 'Tour Privativo do Pelé: O Rei do Futebol' caso for deve ir para outra pagina, se não for nada acontece. 
GestureDetector: Detecta toques no item e se o nome do item for 'Tour Privativo do Pelé: O Rei do Futebol', navega para a rota '/roteiropele'.
![print6](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20013142.png)
width: 8.0, height: 8.0: Define a largura e a altura do indicador como um círculo de 8x8 pixels.
margin: const EdgeInsets.symmetric(vertical: 10.0, horizontal: 2.0): Aplica um espaçamento vertical de 10 pixels e horizontal de 2 pixels entre cada indicador.
decoration: BoxDecoration(...): Define a aparência do indicador.
shape: BoxShape.circle: Define a forma do container como um círculo.
color: _currentIndex == index ? const Color.fromRGBO(0, 0, 0, 0.9) : const Color.fromRGBO(0, 0, 0, 0.4),:
Se _currentIndex for igual ao índice atual do item, define a cor do indicador como preta com opacidade 0.9.
Caso contrário, define a cor como preta com opacidade 0.4.
![print7](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20013331.png)
Coloca os icones em uma linha horizontal
![print8](https://github.com/Giovani-Sousa/AppLitoral/blob/main/Captura%20de%20tela%202024-06-17%20013530.png)
DetailScreen é uma tela que recebe um item específico como argumento e exibe suas informações detalhadas, como nome, imagem e localização.
Ele utiliza widgets básicos do Flutter para criar uma interface simples e informativa para os usuários.