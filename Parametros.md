TextButton
<br>
![text button ](https://github.com/GustavoNascimento27/ProjetoMobile/assets/150342155/8568eaf8-ca5c-434b-84fc-d5ee9adef7f6)
Será usado para exibir o texto na interface, porém ao clicar no widget, redireciona para outro lugar.

Parâmetros:
- onPressed: Função chamada quando o botão é acionado.
- style: define o estilo do texto(fonte,cor,tamanha)
- Data: texto exibido

Icon
<br>
![icon](https://github.com/GustavoNascimento27/ProjetoMobile/assets/150342155/0ea15a41-f42b-48f6-975a-9c2cd93305ea)
Serve para exibir ícones gráficos na inteface do usuário

Parâmetros:
- Side: tamanho do ícone

AppBar
<br>
![app bar](https://github.com/GustavoNascimento27/ProjetoMobile/assets/150342155/712e91a5-3dc4-4b8e-9890-3d218edd6ca0)
Serve para exibir uma barra de aplicativo, onde mais widgets estão armazenados dentro

Parâmetros:
- title: titulo da appBar
- actions: lista de widgets exibidos a direita, como imagens
- leading : lista de widgets exibidos á esquerda, como ícones e botões

Container
É um container retangular utilizado para criar layouts personalizados e combinar outros widgets dentro dele

Parâmetros:
- Cor: cor do container
- width: largura do container
- padding : espaçamento interno
- margem:espaçamento externo
-child: widget filho que o container terá



IconButton
Serve para criar um botão que exibe um ícone em primeiro plano, no app ele é muito utilizado

Parâmetros:
- icon:Widget do ícono exibido no botão
- onPressed: Função chamada quando o botão é pressionado

Image
Define a imagem a ser exibida na interface, sendo muito importante nos elementos visuais do app

Parâmetros:
- Image: objeto do tipo ImageProvider que define a imagem a ser exibida
- fit: Define a adaptação da imagem dentro da aplicação

Text
Serve para exibir texto na interface do app, geralmente estáticos

Parâmetros:
- Data: texto a ser exibido
- Style: Define o estilo do texto