---
description: Regras e padrões do projeto Mural de Oportunidades (UFC/PROGEP)
---

# Regras do Projeto — Mural de Oportunidades

Este diretório reúne os códigos HTML/CSS/JS autocontidos utilizados nas páginas WordPress do **Mural de Oportunidades (PROGEP/UFC)**.

## Arquivos Principais

- `codigo-completo-vagas-corrigido.txt` / `codigo-completo-vagas-corrigido.html`: código completo dos cards das vagas (filtros por unidade/tipo, cards das oportunidades e blocos `.progep-wrapper`).
- `timeline-fases-novo.txt`: código isolado da timeline do edital vigente.
- `codigo-completo-timeline.txt` / `codigo-completo-timeline.html`: código completo da página pós-inscrições (aviso de status + timeline + botão flutuante do WhatsApp + blocos `.progep-wrapper`).
- `bolinha-sem vagas.html`: modelo do bloco de aviso de status (`Sem Vagas Abertas` / `Inscrições Encerradas`).

Sempre que a timeline for alterada, manter `timeline-fases-novo.txt` e o bloco correspondente em `codigo-completo-timeline.txt` / `codigo-completo-timeline.html` sincronizados. Sempre que os cards das vagas forem alterados, manter `codigo-completo-vagas-corrigido.txt` e `codigo-completo-vagas-corrigido.html` sincronizados.

## Regras da Timeline

1. **Datas e animação:**
   - Cada etapa deve usar `class="timeline-step timeline-item-disabled"` com `data-start-date="YYYY-MM-DD"` e `data-active-color`.
   - Os `animation-delay` devem ser sequenciais em incrementos de `0.06s` a partir de `0.00s`.
   - Etapas já passadas que não devam ser exibidas após o encerramento das inscrições devem ser removidas da lista.
2. **Links do edital:**
   - O link da página do edital vigente deve ser aplicado **somente nas entradas de divulgação/publicação** (ex.: divulgação de inscrições deferidas, resultado preliminar, resultado final).
   - **Não inserir** link do edital nas entradas de recursos (ex.: *Recursos contra o indeferimento de inscrição*, *Recursos contra o resultado preliminar*).
   - Todos os links externos devem usar `target="_blank" rel="noopener"`.
3. **Estado `disabled` e ativação automática:**
   - Entradas com link devem permanecer visual e funcionalmente desabilitadas até a data de início via `.phase-title-disabled a` (`color: inherit; text-decoration: none; pointer-events: none; cursor: default;`).
   - Preservar o script de ativação automática por data (`startDate <= todayStr`), que remove as classes `*-disabled` e aplica as classes ativas quando chega a data da etapa.

## Aviso de Status (antes da timeline)

- Em `codigo-completo-timeline.txt`, o aviso fica antes da timeline e **sem** tags `<body>`.
- Quando utilizado para período pós-inscrições, alterar o texto de `"Sem Vagas Abertas"` para `"Inscrições Encerradas"`.
- Manter `.status-vagas` e `.piscar` centralizados via Flexbox (`align-items: center; justify-content: center;`), com tamanho explícito em `.bolinha` (evitando `padding` que cause transbordamento) e animação sutil `inhaleExhale`.

## Rodapé Institucional e Botão Flutuante

- Preservar o botão flutuante do WhatsApp (`.floating-button`) e os blocos `.progep-wrapper` após a timeline.
- Na seção `"Como podemos melhorar?"`, manter o link da pesquisa de experiência: `https://forms.gle/ZFjFUbY74QCHMxRNA` (`target="_blank" rel="noopener"`).
