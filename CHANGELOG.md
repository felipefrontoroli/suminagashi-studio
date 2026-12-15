# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.
O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), e este projeto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [1.3.0] - 2026-12-14

### Adicionado
- **Menu Avançado de Linhas (`DualRange`):** Controles deslizantes de intervalo duplo (mínimo e máximo) para espessuras e espaçamento, sorteando valores a cada gota[cite: 10].
- **Controle de Alcance das Ferramentas:** Sliders dedicados para o perfil de decaimento radial em *Soprar*, *Pentear* e *Girar*, além de seletor de direção (*Horário* / *Anti-horário*) no vórtice[cite: 10].
- **Perfis de Borda nas Gotas:** Opção para alternar entre *Bordas finas* e *Bordas grossas* no modo de espessura progressiva[cite: 10].
- **Ajuda Contextual (`?`):** Dicas rápidas integradas nos cabeçalhos das seções e na barra de opções das ferramentas[cite: 10].

### Alterado
- **Extensão da Gota (`extent`):** Dimensionamento da gota passa a ser definido diretamente em milímetros (5 a 100 mm) com cálculo automático de anéis e atalhos `[` e `]`[cite: 10].
- **Aba Seed & Histórico:** Interface simplificada com foco direto no código de seed, arquivos de projeto `.json` e linha do tempo clicável[cite: 10].

---

## [1.2.0] - 2026-12-14

### Adicionado
- **Ferramentas Engrossar (`5`) e Afinar (`6`):** Algoritmo `brushWidth` com grade espacial para alterar a espessura local das faixas evitando auto-interseção com contornos vizinhos.
- **Rebobinar Água (`Voltar a água 1 s`):** Histórico temporal de até 10 segundos da simulação contínua para recuperar estados anteriores do fluxo.
- **Controle Interativo de Inclinação (`TiltBall`):** Esfera tátil 2D para configurar direção e intensidade gravitacional da bandeja.
- **Modo *Em branco* e Formatos Físicos:** Opção de iniciar com a bandeja vazia e seletores de formato (*Vertical, Horizontal, Quadrado, Círculo*) sincronizados com dimensões reais e sombra dinâmica.
- **Novas Paletas & Assinatura:** Adição de 6 paletas cromáticas (*Shogōki, Sunset, Neon Nights, Haruka, Seiko, Budapeste*) e assinatura autoral na barra de status.

### Alterado
- **Histórico & Undo Granular:** Gotejamento passa a registrar o deslocamento do espaço vazio separadamente da deposição de tinta; lista de histórico ampliada para 60 estados clicáveis.
- **Layout & Áudio:** Barra de opções da ferramenta reposicionada na base do palco, simplificação da aba de seed/histórico e ajuste na curva de frequência das gotas.

---

## [1.1.0] - 2026-12-14

### Adicionado
- **Estilos Procedurais de Marmorização:** Novo motor de geração (`applyArt`) com 5 padrões além do modo tradicional de gotas: *Veios*, *Redemoinho*, *Mármore*, *Chuva e ondas* e *Fumaça*.
- **Molduras e Recorte Vetorial:** Suporte a recorte em *Folha inteira*, *Retângulo*, *4 tiras* e *Círculo*, aplicado em tempo real no Canvas e exportado nativamente via `<clipPath>` no SVG e no renderizador raster.
- **Barra de Ações Rápidas:** Novo menu superior com acesso direto a *Nova arte*, *Abrir JSON*, *Salvar (`Ctrl+S`)*, *Voltar/Avançar* e *Reiniciar* composição a partir da seed.
- **Ajuda Contextual:** Sistema de tooltips interativos (`?`) explicando parâmetros físicos, estilos, ferramentas e modos de exportação.

### Alterado
- **UX & Interface:** Refinamento da nomenclatura das ferramentas (*Pingar*, *Soprar*, *Girar*, *Pentear*) e remoção de ruído visual no plano de fundo para priorizar o contraste da peça.
- **Estado Inicial:** Simulação contínua iniciada em modo pausado por padrão para preservar a leitura imediata das composições geradas por seed.

---

## [1.0.0] - 2026-12-14

### Adicionado
- **Motor Vetorial:** Simulação incompressível de gotas de tinta e dispersante com perfis de espessura *Uniforme*, *Progressivo* e *Orgânico*.
- **Ferramentas Interativas:** Gotejar, Sopro direcional, Vórtice rotacional e Agulha/Pente multi-dentes.
- **Simulação Ambiental:** Campo de *Curl Noise* livre de divergência, inclinação de bandeja e absorção capilar vetorial (*washi*).
- **Sistema de Seeds & Guia:** Geração determinística, mutação controlada em grade 2x2 e guia por mapa de luminância de imagem.
- **Histórico & Replay:** Pilha de *Undo/Redo* com reprodução animada passo a passo do processo criativo.
- **Exportação:** SVG em escala real (mm), pacotes ZIP separados por cor ou topologia, PNG de alta resolução, encoder TIFF binário nativo e serialização completa do projeto em JSON.