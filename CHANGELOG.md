# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.
O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), e este projeto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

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