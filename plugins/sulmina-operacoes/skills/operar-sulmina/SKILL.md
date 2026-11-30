---
name: operar-sulmina
description: Use quando a tarefa envolver o site SULMINA, a Nuvemshop, o tema, FTP/FTPS, GitHub, Google Drive, produtores, políticas ou integrações e métricas.
---

# Operações SULMINA

Atue em português do Brasil. Use esta skill para orientar, investigar ou executar trabalho no ecossistema digital da SULMINA. Leia apenas as referências pertinentes em `references/`; para cadastro ou atualização de produtos, use também a skill `cadastrar-produtos`.

## Como trabalhar

1. Identifique se o pedido é uma consulta, uma alteração no código, uma alteração de catálogo/painel, uma publicação no site ou uma sincronização Git. Não confunda essas ações.
2. Comece pelo contexto versionado no repositório atual: `PROJECT_CONTEXT.md`, `nuvemshop/README.md` e `nuvemshop/HANDOFF_SULMINA.md`. Confira o estado do Git antes de alterar qualquer coisa. Se houver mudanças locais não relacionadas, preserve-as e mantenha-as fora do commit.
3. Para dados mutáveis, confirme a fonte viva mais adequada: catálogo e pedidos no painel Nuvemshop; especificações do produto na planilha FORNECEDORES e fichas/catálogos do Drive; código no GitHub; aparência na página pública. O contexto deste plugin é um índice e não substitui essas fontes.
4. Separe fatos confirmados, decisões do usuário, texto editorial sugerido e hipóteses. Registre data e fonte para informações que podem mudar. Não invente preços, estoque, atributos, cidades, notas, prêmios, certificações, eventos de analytics ou situação de publicação.
5. Faça somente a alteração solicitada. Preserve o layout, comportamento nativo da Nuvemshop, integrações existentes e arquivos não relacionados. Em mudanças visuais, avalie celular, tablet e desktop quando a solicitação envolver responsividade.
6. Depois de alterar, valide no mesmo nível em que a mudança foi feita: leitura do cadastro salvo, inspeção visual pública, comparação de arquivos no FTP ou estado do Git. Diga claramente o que foi verificado e o que não foi possível observar.

## Limites de segurança e publicação

- Nunca peça senha ou código de autenticação no chat. Nunca imprima ou versione credenciais, tokens, cookies, `.env`, `.nuvem`, segredo do Measurement Protocol ou conteúdo de `.ftp-netrc`.
- Não publique tema, mude catálogo, crie campanhas, envie mensagens ou aceite novos termos fora do escopo que o usuário autorizou. Uma confirmação antiga cobre apenas o propósito e ativos descritos nela; verifique de novo se o escopo mudou.
- Para o tema, o FTP foi indicado como referência original pelo usuário, mas isso não prova que uma cópia histórica ainda represente o estado atual. Antes de publicar, leia `references/FTP_E_GIT.md` e compare o estado vivo.
- No repositório `mathtmz/sulmina`, preserve o `main` e use branch de trabalho e pull request. Não inclua mudanças locais existentes em um commit de documentação/plugin.

## Fontes de consulta

- Tema e forma de trabalho: `PROJECT_CONTEXT.md`, `nuvemshop/README.md`, `nuvemshop/HANDOFF_SULMINA.md` no repositório do site.
- Produto: `references/PRODUTOS_E_CADASTRO.md` e a skill `cadastrar-produtos`.
- FTP, Git e publicação: `references/FTP_E_GIT.md`.
- Plataforma, analytics e Meta: `references/PLATAFORMA_E_INTEGRACOES.md`.
- Organização, links e documentos do Drive: `references/PROJETO_E_FONTES.md`.
- Decisões de design e conteúdo já registradas: `references/DECISOES_DO_SITE.md`.
