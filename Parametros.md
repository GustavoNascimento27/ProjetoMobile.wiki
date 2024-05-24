TextButton
Será usado para exibir o texto na interface, porém ao clicar no widget, redireciona para outro lugar.

Parâmetros:
- onPressed: Função chamada quando o botão é acionado.
- style: define o estilo do texto(fonte,cor,tamanha)
- Data: texto exibido

Icon
Serve para exibir ícones gráficos na inteface do usuário

Parâmetros:
- Side: tamanho do ícone

AppBar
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