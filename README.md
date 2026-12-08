# Apresentação PICAPS

Página da apresentação institucional da **Plataforma de Inteligência Cooperativa com Atenção Primária à Saúde (PICAPS)**, com os blocos CIE, CTIS, PICAPS, SECS e Entregas (cartografias e painéis), da Fiocruz Brasília.

- Coordenação: Wagner Martins
- Elaboração: Letícia Albuquerque de Jesus

## Como funciona

A página (`index.html`) mostra a apresentação do Canva incorporada. Tudo o que for alterado no Canva aparece aqui automaticamente, sem precisar mexer no código.

Abaixo da apresentação há atalhos diretos para as cartografias em Power BI.

## Publicar no GitHub Pages

1. Em **Settings → General → Danger Zone**, mude a visibilidade do repositório para **Public**.
2. Em **Settings → Pages**, em *Build and deployment*, escolha **Deploy from a branch**, branch **main**, pasta **/ (root)** e salve.
3. Em alguns minutos a página fica disponível em `https://eduardasilva96-code.github.io/apresentacao-picaps/`.

## Atualizar a lista de painéis

Os links das cartografias ficam no fim do `index.html`, dentro de `<ul class="paineis">`. Para incluir um painel novo, copie uma linha `<li>…</li>` e troque o nome e o link.
