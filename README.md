# Gerador de aviso de fila HCSP

Ferramenta da equipe de suporte (Portal Telemedicina) para montar o aviso de status da fila e enviar no grupo dos médicos.

## Como usar

1. Selecione o resumo do topo do painel (Na Fila, Em Atendimento, Quarentena, Total) e copie com Ctrl+C.
2. Cole na caixa da página.
3. Marque quais itens devem aparecer na mensagem (a escolha fica salva no navegador).
4. Clique em **Copiar mensagem** e cole no grupo.

## Alerta de fluxo

Com base na fila comum ("Na Fila"):

| Na fila | Rótulo |
|---|---|
| até 50 | nenhum |
| 51 a 100 | 🔴 FLUXO INTENSO |
| acima de 100 | 🚨 FLUXO CRÍTICO |

Para mudar os limites, edite a linha com `n>100` e `n>50` no `index.html`.

## Publicar no GitHub Pages

1. Suba `index.html` e `README.md` na raiz de um repositório.
2. Em **Settings → Pages**, escolha a branch `main` e a pasta `/ (root)`.
3. O link da equipe aparece na mesma tela em alguns minutos.

A página roda inteira no navegador: nenhum dado do painel é enviado para fora.

---
Marlon – Suporte madrugada
