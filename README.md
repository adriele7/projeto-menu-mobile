Projeto: Página Única Vibrante e Responsiva

Este projeto consiste em uma página web moderna, focada em performance e experiência do usuário (UX), implementando um design vibrante e animado e garantindo responsividade completa com um menu de navegação "hamburger" interativo para dispositivos móveis.

🚀 Sobre o Projeto

O projeto combina uma estética visual arrojada, utilizando fontes customizadas, gradientes animados e transições CSS (hover, transform), com a funcionalidade essencial de navegação móvel. A página única (index.html) apresenta seções claras (Início, Galeria, Depoimentos e Contato).

A interatividade principal reside no menu mobile, que se adapta perfeitamente a qualquer tamanho de tela.

🛠️ Tecnologias e Conceitos Abordados

CSS3 Avançado:

Animações (@keyframes): Utilizadas para criar efeitos de fundo (gradientShift), botões (pulseButton) e entrada de elementos (bounceIn, slideInUp).

Estilização Vibrante: Uso intensivo de linear-gradient, text-shadow e box-shadow para dar profundidade e vida aos elementos.

Media Queries (@media): Implementação do design responsivo com breakpoint em 992px, escondendo o menu de desktop e exibindo o ícone mobile.

Variáveis CSS (:root): Para gerenciamento fácil das cores vibrantes.

HTML5 Semântico:

Estrutura clara com tags header, main, section, nav e footer.

Uso de atributos de acessibilidade (aria-label) no ícone do menu.

JavaScript (Menu Mobile):

document.querySelector e addEventListener: Para selecionar e reagir ao clique do usuário.

element.classList.toggle('active'): A técnica moderna para alternar o estado visual do menu (abrir/fechar) via classe CSS.

Fechamento Automático: O menu se fecha ao clicar em qualquer link de navegação, otimizando a UX mobile.

💻 Como Executar

O projeto é 100% Front-End e estático.

Baixar o Projeto: Clone ou baixe os arquivos do repositório.

Abrir: Navegue até a pasta do projeto e abra o arquivo index.html em seu navegador.

Visualização Responsiva: Redimensione a janela do navegador para uma largura menor que 992 pixels para ver o menu "hamburger" aparecer e teste sua interatividade.

🔗 Estrutura do Projeto

index.html: Contém toda a estrutura e o conteúdo da página.

style.css: Contém toda a estilização, animações e regras de responsividade.

script.js: Contém a lógica JavaScript para o menu mobile.

assets/: Contém as imagens de fundo e da galeria (utilizadas através de links diretos no HTML).
