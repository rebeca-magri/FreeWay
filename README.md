# ⚽ FreeWay - Edição Futebol (CR7 Arcade)

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-000000?style=for-the-badge&logo=python&logoColor=yellow)
![POO](https://img.shields.io/badge/Arquitetura-POO-4CAF50?style=for-the-badge)

## 1. Sobre o Projeto

Este projeto foi desenvolvido como parte da minha jornada prática de aprendizado em **Desenvolvimento de Sistemas**, aplicando Programação Orientada a Objetos (POO), lógica de movimentação 2D e detecção de colisão em Python.

Inspirado no clássico jogo arcade *Freeway* (Atari), criei uma versão temática de futebol onde controlo o Cristiano Ronaldo (CR7) em uma travessia pelo gramado, desviando de rivais em alta velocidade para completar travessias e vencer a partida. O objetivo deste repositório no meu portfólio é demonstrar minha capacidade de transformar regras de jogo em código modular, limpo e interativo.

---

## 2. O que o Projeto Faz

O jogo funciona como um *arcade* de reflexos e travessia em janela `800x500`, contando com um ciclo completo de partida:

* **Máquina de Estados (Fluxo de Telas):** Gerenciamento dinâmico entre as telas `INICIO`, `JOGANDO`, `PERDEU` e `VENCEU`, permitindo reiniciar o jogo instantaneamente ao pressionar `Enter` sem precisar fechar a janela.
* **Movimentação Direcional Completa:** Controle livre do jogador nos 4 eixos (`Cima`, `Baixo`, `Esquerda` e `Direita`) com tratamento de limites de borda da tela.
* **Sistema de Travessia e Pontuação:** O objetivo é atravessar o campo do topo até a linha de fundo (`y >= 500`). Cada travessia concluída soma `+1 ponto` (exibido visualmente como corações `<3` no HUD), reposiciona o jogador no início e dispara o efeito sonoro comemorativo (`suuuurcr7.mp3`). Ao completar **3 travessias**, o jogador vence a partida.
* **Obstáculos Dinâmicos com Velocidade Aleatória:** Múltiplos adversários (Messi e Neymar) cruzam o campo horizontalmente em diferentes alturas e velocidades sorteadas a cada ciclo (`random.randint`), exigindo tempo de reação e estratégia.
* **Detecção de Colisão:** Qualquer toque nos adversários durante a travessia encerra a tentativa e leva à tela de *Game Over*.

---

## 3. Tecnologias e Tomada de Decisão

* **Python 3**
* **Pygame**
* **Módulos Nativos (`random`, `os`, `sys`)**

**Por que escolhi construir com Python e Pygame?**
Em vez de utilizar *game engines* prontas que automatizam física e colisões, escolhi desenvolver com **Pygame** para dominar os fundamentos por trás dos bastidores: controle de *frame rate* a 60 FPS (`clock.tick(60)`), atualização de coordenadas no plano cartesiano, manipulação de sprites e gerenciamento de eventos de teclado em tempo real.

---

## 4. Boas Práticas Aplicadas

Para manter o código organizado, legível e preparado para evolução, apliquei boas práticas de engenharia de software:

* **Programação Orientada a Objetos (POO) e Separação de Responsabilidades:** Dividi a lógica em módulos distintos (`main.py`, `classe_jogador.py`, `classe_inimigo.py` e `caminho_relativo.py`). Cada entidade encapsula seus próprios estados e comportamentos (`andar()`, `exibir()`, `voltar()`), deixando o loop principal limpo e fácil de ler.
* **Colisão *Pixel-Perfect* com `pygame.mask`:** Substituí colisões por caixas retangulares tradicionais pelo cálculo de máscaras de pixels (`pygame.mask.from_surface` e `.overlap()`). Assim, a colisão só acontece quando os pixels visíveis do personagem realmente encostam nos pixels dos adversários, evitando colisões injustas nas áreas transparentes das imagens.
* **Portabilidade para Executável (`resource_path`):** Implementei a resolução dinâmica de caminhos compatível com `sys._MEIPASS`, permitindo que o projeto seja empacotado em um arquivo executável (`.exe`) via **PyInstaller** sem perder o acesso às pastas de imagens e áudios.

---

## 5. Como Executar Localmente

Para rodar o jogo na sua máquina, siga os passos abaixo:

1. **Certifique-se de ter o Python instalado** (versão 3.8 ou superior).
2. **Clone este repositório** no seu terminal:
   ```bash
   git clone [https://github.com/rebeca-magri/FreeWay.git](https://github.com/rebeca-magri/FreeWay.git)
   ```

3. **Acesse a pasta do projeto:**
   ```bash
   cd FreeWay
   ```

4. **Instale a biblioteca Pygame:**
   ```bash
   pip install pygame
   ```

5. **Execute o jogo:**
   ```bash
   python main.py
   ```
   *(Nota: caso os arquivos na sua pasta local estejam nomeados como `main_3.py` ou `classe_jogador_2.py`, certifique-se de manter os nomes dos imports sincronizados ou renomeá-los para `main.py` e `classe_jogador.py` antes de executar).*

---

## 6. Contato

Ficou com alguma dúvida ou quer conversar sobre oportunidades na área de desenvolvimento? Vamos nos conectar!

* **GitHub:** [github.com/rebeca-magri](https://github.com/rebeca-magri)
