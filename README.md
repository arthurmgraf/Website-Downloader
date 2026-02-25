# Website Downloader

Ferramenta web para baixar réplicas completas de sites e usá-las como **templates de referência para desenvolvimento frontend com IA**.

## Para que serve?

Quando você está desenvolvendo interfaces com IA (v0, Cursor, Lovable, bolt.new, etc.), uma das formas mais eficientes de trabalho é fornecer um site real como referência visual. O problema é que passar uma URL nem sempre funciona — a IA pode não ter acesso, o site pode exigir login, ou você quer trabalhar offline.

Este projeto resolve isso: você cola a URL de qualquer site, e ele baixa uma réplica completa com HTML, CSS, imagens e fontes prontos para você entregar como contexto para a IA.

**Fluxo de uso:**
1. Encontrou um site com o layout, componente ou estilo que quer replicar
2. Baixe com esta ferramenta
3. Entregue o ZIP como referência para a IA gerar o seu frontend

## Funcionalidades

- Download completo de sites (HTML, CSS, JS, imagens, fontes)
- Renderização de JavaScript com Playwright/Chromium — captura o conteúdo como o browser vê
- Captura de imagens lazy-loaded (rola a página automaticamente antes de exportar)
- Suporte a SPAs modernas (Next.js, Gatsby, Nuxt, etc.)
- Exportação em arquivo ZIP pronto para uso
- Interface simples com logs de progresso em tempo real
- Limpeza automática dos arquivos temporários após o download

## Rodando localmente

### Requisitos

- Python 3.11+
- [uv](https://github.com/astral-sh/uv) (gerenciador de pacotes)

### Instalação

```bash
uv sync
uv run playwright install chromium
uv run python app.py
```

Acesse `http://localhost:5001`, cole a URL do site que quer baixar e clique em **Baixar Réplica**.

## Deploy em produção

Veja [DEPLOY.md](DEPLOY.md) para instruções no Render e [RAILWAY_DEPLOY.md](RAILWAY_DEPLOY.md) para o Railway.

O Railway é a opção recomendada por ter mais RAM (8GB), o que é importante para o Playwright rodar sem problemas.

## Estrutura do projeto

```
├── app.py           # API Flask com SSE para logs em tempo real
├── downloader.py    # Lógica de captura e processamento do site
├── templates/
│   └── index.html   # Interface do usuário
├── Dockerfile       # Configuração para deploy em container
└── requirements.txt # Dependências Python
```

## Como funciona por dentro

1. **Captura** — Playwright abre o site como um browser real e intercepta todos os recursos de rede
2. **Scroll** — Rola a página para forçar carregamento de imagens lazy-loaded
3. **Processamento** — BeautifulSoup reescreve as URLs dos assets para caminhos locais
4. **Limpeza** — Remove scripts de hydration e bibliotecas de scroll que quebrariam a visualização offline
5. **Empacotamento** — Gera um ZIP com tudo organizado

## Licença

MIT
