# Changelog

Todas as mudanças notáveis neste projeto serão documentadas neste arquivo.
O formato é baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.0.0/), e este projeto adere ao [Semantic Versioning](https://semver.org/lang/pt-BR/).

## [1.0.0] - 2026-12-14

### Adicionado
- **Motor Vetorial:** Simulação incompressível de gotas de tinta e dispersante com perfis de espessura *Uniforme*, *Progressivo* e *Orgânico*.
- **Ferramentas Interativas:** Gotejar, Sopro direcional, Vórtice rotacional e Agulha/Pente multi-dentes.
- **Simulação Ambiental:** Campo de *Curl Noise* livre de divergência, inclinação de bandeja e absorção capilar vetorial (*washi*).
- **Sistema de Seeds & Guia:** Geração determinística, mutação controlada em grade 2x2 e guia por mapa de luminância de imagem.
- **Histórico & Replay:** Pilha de *Undo/Redo* com reprodução animada passo a passo do processo criativo.
- **Exportação:** SVG em escala real (mm), pacotes ZIP separados por cor ou topologia, PNG de alta resolução, encoder TIFF binário nativo e serialização completa do projeto em JSON.