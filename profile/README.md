# rats

**rats** significa **Rust App TUI**. O ecossistema reúne aplicações em Rust com interfaces em [Ratatui](https://ratatui.rs/). As aplicações podem usar a mesma interface no terminal, via Crossterm, e em janela, com renderização via wgpu.

## Aplicações

- [rat-editor](https://github.com/Rats-Software-Nest/rat-editor) — editor de texto e código.

## Bibliotecas compartilhadas

| Repositório | Finalidade |
| --- | --- |
| [rats-core](https://github.com/Rats-Software-Nest/rats-core) | Contratos fundamentais das aplicações. |
| [rats-runtime](https://github.com/Rats-Software-Nest/rats-runtime) | Ciclo de execução compartilhado entre os backends. |
| [rats-terminal](https://github.com/Rats-Software-Nest/rats-terminal) | Backend de terminal com Crossterm. |
| [rats-wgpu](https://github.com/Rats-Software-Nest/rats-wgpu) | Backend gráfico para executar interfaces Ratatui em janela. |
| [rats-input](https://github.com/Rats-Software-Nest/rats-input) | Normalização de eventos de entrada e atalhos. |
| [rats-config](https://github.com/Rats-Software-Nest/rats-config) | Configuração TOML em camadas. |
| [rats-widgets](https://github.com/Rats-Software-Nest/rats-widgets) | Componentes de interface em Ratatui. |
| [rats-theme](https://github.com/Rats-Software-Nest/rats-theme) | Cores semânticas e temas, incluindo o **rats Original**. |
| [rats-assets](https://github.com/Rats-Software-Nest/rats-assets) | Recursos incorporáveis da identidade visual. |
