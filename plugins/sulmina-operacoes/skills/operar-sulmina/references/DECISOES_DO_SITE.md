# Decisões e personalizações registradas do site

Estas são decisões e entregas anotadas no projeto/conversa, não uma prova de que cada detalhe continua publicado. Compare com o Git atual, FTP, painel e página pública antes de dizer que o comportamento está ativo.

## Componentes e navegação

- A listagem `/produtos/` e a Loja devem apresentar cartões consistentes, com informação que venha do cadastro do produto. Cartões relacionados também devem usar o mesmo padrão e alturas visuais uniformes.
- Os cartões de café exibem nome, origem/produtor, cidade, torra, notas e preço promocional quando existirem no cadastro. Não mostre dados genéricos de reserva nem invente informações.
- Home: módulo de produtores com exatamente os perfis preenchidos, sem espaço de card vazio; grade dos cafés com quatro cards por linha/carrossel no desktop, adaptação para telas menores e ordem aleatória dos cafés a cada entrada conforme decisão anterior. Confirme no código e em tela antes de tratar como estado atual.
- Loja: botão “Filtrar” abre painel para escolha e aplicação; painel inicia fechado; categorias/opções devem existir entre os produtos. A interface deve funcionar em celular, tablet e desktop sem sidebar sempre visível, sem reservar um vão no fluxo ou deixar cards rolarem por trás do acionador.
- Header compacto/mobile: pedidos de alinhamento incluem menu hambúrguer à esquerda antes da logo quando o menu colapsa; ícones do lado direito alinhados à direita em tablet vertical; lupa alinhada com os demais ícones e busca expandindo para a esquerda ao clicar; logo centrada verticalmente quando o header encolhe. Confirme o HTML/CSS/JS atual, porque há alterações locais não commitadas relatadas no último estado do clone conhecido.
- A área de conta deve ter ícone circular de pessoa entre busca e carrinho; clique abre modal/tooltip com ações para entrar ou criar conta, ou “Acessar pedidos” se autenticado. Verifique a navegação autenticada nativa da Nuvemshop em vez de presumir estado de login no tema.
- No menu móvel, o link de conta solicitado foi alinhado pela margem esquerda dos outros itens. “Nossa História” e “Jornal” foram pedidos ocultos em menu/header enquanto não estivessem prontos.

## Promoção, produto, carrinho e frete

Regras confirmadas pelo usuário na conversa:

- desconto de lançamento de 10% no site;
- 15% de desconto quando o carrinho contém três produtos ou mais, calculado sobre o preço cheio e substituindo o desconto de 10%;
- frete grátis para compra acima de R$150. A promoção de 15% e o frete grátis têm gatilhos separados: quantidade para desconto, valor de compra para frete.

Confirme se regras, valores e campanha continuam válidos no painel antes de ajustar código ou comunicar a oferta.

Apresentação pedida: preço cheio, desconto e valor final claramente discriminados quando houver desconto. No resumo do carrinho, exibir somente subtotal sem frete, desconto (apenas se houver), frete e total; não chamar produto removido de desconto. Evitar exibir uma oferta redundante “15% OFF...” quando a linha de desconto já mostra esse valor. A mudança de quantidade não deve mostrar por instantes um desconto transitório incorreto.

Pedidos registrados: remover a tabela antiga de promoção progressiva da página de produto; deixar apenas a informação da promoção atual; retirar consulta de frete da página de produto (carrinho/checkout continuam sendo lugares de consulta); retirar barra de progresso de frete da página de produto quando o pedido mais recente assim especificou. No carrinho/locais restantes da barra, o texto da faixa de progresso deve mencionar a oferta de 15% quando fizer sentido, além da condição do frete. Remover a antiga faixa marrom de frete grátis no produto quando confirmado no handoff.

As alterações de banner tiveram várias iterações (ordem/mensagem/tamanho/posição). Verifique o banner vivo ou o último pedido aprovado; não deduza a copy final a partir de uma captura antiga.

## Páginas e conteúdo

- Página de produtores: biografias completas, com texto de 5 a 7 linhas como decisão editorial; nome, cidade e um ponto de destaque no selo; dados dinâmicos pelo cadastro do tema.
- FAQ foi revisto para ficar coerente com Termos de Uso e Trocas e Devoluções. Páginas institucionais usam conteúdo nativo da Nuvemshop e templates CSS/HTML ajustados.
- Trocas e devoluções: loja exclusivamente online, produtos alimentícios. O texto deve seguir a regra vigente e fontes legais oficiais; em histórico editorial o usuário pediu prazo de arrependimento no mínimo aplicável. Usuário também pediu instruções para preservar o produto e fotos da caixa externa SULMINA danificada para análise. Mais tarde pediu retirar trechos específicos sobre abertura da embalagem, 30 dias e efeitos da falta de fotos. Releia o texto publicado atual e pesquise legislação oficial vigente antes de redigir aconselhamento jurídico; não recoloque automaticamente os trechos removidos.
- Política de privacidade: dados de contato informados no cadastro Nuvemshop deveriam ser usados para preencher o texto; nunca copie dados pessoais sensíveis para o plugin. Confira cadastro atual e conformidade para analytics/Meta.
- Página de pré-lançamento: uma chamada e contador foram solicitados para 26/11/2026 às 19h -03:00. Essa data passou; não reutilize a campanha como atual. Foi publicada/validada em um fluxo anterior; somente volte a alterar se pedido.

## Estado do código

O handoff do tema relata que várias mudanças foram publicadas por FTP, incluindo cartões, filtros, produtores e compra. Contudo, o clone de trabalho também teve alterações locais de header/search e `.DS_Store` sem commit no último estado conhecido. Preserve-as e verifique branch/arquivos remotos; não diga que a versão publicada corresponde ao clone até comparar.
