# 🐍 Snake Retro

Um jogo clássico Snake desenvolvido em JavaScript com visual retrô inspirado em monitores CRT antigos.

## 🎮 Como Jogar

- Use as **setas do teclado** para mover a cobra
- Pressione **Espaço** para iniciar/pausar o jogo
- Coma os pontos verdes (●) para crescer e ganhar pontos
- Evite colidir com o próprio corpo
- A velocidade aumenta a cada 5 pontos coletados

## ✨ Características

- **Visual Retrô**: Efeito CRT com scanlines e animações
- **Progressão de Velocidade**: O jogo fica mais rápido conforme você pontua
- **Travessia de Paredes**: A cobra pode atravessar as bordas da tela
- **Sistema de Recordes**: Seu melhor score fica salvo no navegador
- **Controles Responsivos**: Funciona tanto com teclado quanto com os botões na tela

## 🛠️ Tecnologias Utilizadas

- HTML5 Canvas para renderização do jogo
- JavaScript vanilla para a lógica do jogo
- CSS3 com efeitos visuais avançados (gradientes, sombras, animações)
- LocalStorage para salvar recordes

## 🚀 Como Executar

1. Clone este repositório:
```bash
git clone https://github.com/DevGGnzr/jogo_snake.git
```

2. Abra o arquivo `index.html` em seu navegador

Ou acesse diretamente: [Jogar Snake Online](https://devggnzr.github.io/jogo_snake/)

## 📝 Configurações do Jogo

No arquivo `script.js`, você pode modificar:
- `GRID`: Tamanho da grade (padrão: 20x20)
- `BASE_INTERVAL_MS`: Velocidade inicial (menor = mais rápido)
- `WRAP_WALLS`: Permite atravessar paredes (padrão: true)
- `START_LENGTH`: Tamanho inicial da cobra (padrão: 5)

## 🎨 Paleta de Cores

- Verde principal: `#1cff66`
- Fundo escuro: `#0a0f0c`
- Painel: `#0f1915`
- Linhas: `#163025`

## 📱 Responsividade

O jogo é responsivo e se adapta a diferentes tamanhos de tela, mantendo a proporção e jogabilidade em dispositivos móveis e desktop.

---

Desenvolvido com ❤️ por DevGGnzr