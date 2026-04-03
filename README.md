Fiz inspirado em alguns bonanzas da vida, é siples, porém o foco é o java e o desenvolvimento de sistemas de combos e bonus.

De forma mais séria agora: 
HTML5JavaScriptCSS3
Um jogo de slot machine estilo "Cluster Pays" desenvolvido inteiramente em um único arquivo HTML. O projeto foca em performance, animações CSS fluidas, lógica de cascata (cascading reels) e feedback visual imersivo sem dependência de imagens pesadas ou frameworks complexos.

Candy Drop Game

🚀 Funcionalidades
O Candy Drop não é apenas um slot visual, ele possui uma engine de jogo completa com as seguintes características:

Mecânica de Cluster Pays: Vitórias são determinadas por agrupamentos de 5 ou mais símbolos iguais adjacentes (horizontal e vertical).
Sistema de Cascata (Cascading Reels): Símbolos vencedores desaparecem, novos símbolos caem de cima, permitindo vitórias consecutivas em um único giro.
Multiplicador Progressivo: A cada cascata consecutiva, o multiplicador de vitória aumenta (até 50x no modo Insano).
Lógica Emocional (Engajamento): O jogo detecta sequências de derrotas ("loss streak") e ativa eventos de "Near Miss" (Quase!) ou força "Big Wins" para manter a experiência dinâmica.
Sistema de Bônus:
Scatters: 4 ou mais símbolos Scatter ativam 10 Giros Grátis.
Bonus Buy: Opção de comprar bônus nos níveis Bronze, Prata e Ouro com multiplicadores garantidos.
Áudio Sintetizado: Efeitos sonoros gerados em tempo real via Web Audio API (não requer arquivos mp3/wav externos).
Design Responsivo: Interface adaptável para Desktop e Mobile usando Tailwind CSS e CSS customizado.
🛠️ Tecnologias Utilizadas
HTML5: Estrutura semântica do jogo.
CSS3: Animações complexas (keyframes), clip-path para desenhar os símbolos (sem imagens), gradientes e layout flexbox/grid.
Tailwind CSS (CDN): Utilitários de estilo para agilizar o desenvolvimento da UI.
JavaScript (Vanilla ES6+): Toda a lógica do jogo, incluindo:
Algoritmos de geração de grid com pesos (RNG).
Busca em profundidade (DFS) para detectar clusters.
Sistema de partículas e câmera (shake/zoom).
Gerenciamento de estado (State Management).
Font Awesome: Ícones da interface.
🎮 Como Jogar
Aposta: Use os botões + e - para ajustar o valor da aposta.
Girar: Pressione o botão central SPIN.
Auto: Configure o jogo para girar automaticamente (ex: 50 vezes).
Turbo: Ative o modo turbo para acelerar as animações.
Bônus: Compre Giros Grátis diretamente clicando nos botões de Bronze, Prata ou Ouro.
Símbolos:

❤️ a 🔺: Símbolos de pagamento baixo a médio.
💎 👑: Símbolos Premium (maior pagamento).
⭐ (Scatter): Ativa Giros Grátis.
📦 Como Executar
Como este é um projeto Single File Application, não é necessário instalar Node.js, NPM ou configurar build steps.

Clone este repositório:
git clone https://github.com/seu-usuario/candy-drop.git
Navegue até a pasta do projeto:
cd candy-drop
Abra o arquivo index.html diretamente no seu navegador ou use um servidor local (recomendado para melhor performance de áudio):
# Usando Pythonpython -m http.server# Ou usando VS Code Live Server
⚙️ Configuração e Customização
O código foi modularizado dentro do <script> para facilitar ajustes de balanceamento:

Alterar Probabilidades (RTP)
No objeto SYMS, você pode ajustar os pagamentos (pays) ou no vetor de pesos BASE_WEIGHTS para alterar a frequência dos símbolos.

const BASE_WEIGHTS = [30, 25, 20, 15, 10, 8, 5, 3, 4]; // Indices correspondem aos símbolos. Maior número = maior frequência.
Ajustar Passos de Aposta
Modifique o array BET_STEPS para mudar os valores disponíveis:

javascript

const BET_STEPS = [1, 2, 5, 10, 20, 50, 100, 200, 500];
Velocidade do Jogo
A constante SPEED controla o multiplicador de duração de todas as animações:

javascript

const SPEED = 1.2; // 1.0 é normal, 2.0 é duas vezes mais lento
📜 Estrutura do Código
CSS: Contém toda a estilização, incluindo animações de near-miss, big-win, e a criação geométrica dos símbolos via clip-path.
State (GS): Objeto global que mantém o saldo, estado de giro, multiplicadores e estatísticas.
Grid Logic: Funções responsáveis por gerar o grid, encontrar clusters (algoritmo de flood fill) e aplicar gravidade.
Render System: Atualiza o DOM de forma performática, evitando reflows desnecessários durante as animações de cascata.
Audio System: Classe sintetizador que cria ondas sonoras (sine, square, sawtooth) para feedback auditivo imediato.
⚠️ Aviso Legal
Este projeto foi desenvolvido exclusivamente para fins educacionais, de portfólio e demonstração técnica.

O jogo utiliza dinheiro virtual (fictício). Não envolve dinheiro real.
O código não deve ser utilizado para criar sites de jogos de azar ilegais ou sem licença apropriada.
Os algoritmos de "Emoção" e "Near Miss" são simulados para demonstrar técnicas de Game Design e retenção de usuário, e não garantem resultados reais.
