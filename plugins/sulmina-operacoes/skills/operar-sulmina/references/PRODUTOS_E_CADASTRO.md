# Produtos, produtores e cadastro

## Fontes e prioridade

Use `cadastrar-produtos` para executar cadastro ou correção. Confira antes o produto atual no painel Nuvemshop e a planilha/ficha/catálogo atual do Drive. A planilha FORNECEDORES tem referências a anúncio e a dados técnicos, mas há divergências históricas. Uma fonte antiga não confirma preço, estoque ou disponibilidade atuais. Preserve preço, estoque, imagens, variações, URLs, peso e códigos existentes, salvo solicitação e fonte válida.

Não invente origem, variedade, processo, notas, classificação, prêmio, certificação, cidade ou alegação. Separe fatos da fonte, redação sugerida e lacunas. Um pedido explícito para cadastrar/atualizar autoriza salvar o escopo claro; pergunta ou auditoria, sem pedido de mudança, não autoriza salvar.

## Convenções do catálogo

- A unidade recorrente cadastrada é 250 g conforme confirmação do usuário, mas o tema deve ler peso e variantes do cadastro atual. Não fixe 250 g em HTML/JavaScript nem assuma que todo produto futuro terá esse peso.
- Quando houver variantes, use as opções nativas de grão/moagem. Os rótulos visuais exibidos pelo tema são dinâmicos, como `Grãos | 250g` e `Moído | 250g`, com o peso vindo do cadastro do produto.
- O título deve combinar produtor, notas sensoriais verificadas e linha/lote. Para os dois cafés COOPFAM, o usuário pediu que as notas apareçam como nos outros produtos e que “Familiar Sustentável” ou “Feminino Sustentável” fique no final do título. A classificação aprovada é “lote selecionado”, não “café especial” para essas linhas. Confira os dados atuais antes de reutilizar.
- O usuário confirmou em 22/11/2026 que todos os cafés Grão Bão são **nanolotes**. Não reintroduza “microlote” por divergência de planilha antiga sem confirmar.
- Em cadastro de Grão Bão, use os dados reais do produto; uma conferência histórica associou GB1 a mel, tangerina e frutas vermelhas; GB4 a caramelo, laranja e chocolate amargo; GB5 a maracujá, melaço e chá preto. São referências de 22/11/2026, não substituem catálogo atual.
- As duas linhas COOPFAM identificadas são Familiar Sustentável e Feminino Sustentável. O registro histórico inicial incluiu preço de R$44,90 e estoque de 10 unidades por opção (grão/moído), mas são valores datados; nunca os use como preço ou estoque vigente sem ler o painel.
- Doceira Coffees: cidade corrigida para Campos Gerais/MG (antes houve uma informação equivocada de Campo do Meio). Grão Bão: Campos Gerais/MG. COOPFAM: região de Poço Fundo/MG, conforme perfil anterior; confirme a grafia e o dado com a ficha vigente.

## Tags usadas no tema

Conserve o padrão existente e leia o tema atual antes de introduzir tags novas:

- produtor: `produtor:doceira-coffees`, `produtor:grao-bao`, `produtor:coopfam`.
- torra: `torra:clara`, `torra:media`, `torra:escura`.
- moagem: `moagem:grao`, `moagem:moido` (quando o filtro se aplicar ao produto/estrutura de variantes).
- notas: `nota:chocolate`, `nota:caramelo`, `nota:laranja`, `nota:floral`, `nota:nozes`, `nota:mel`, `nota:frutado`; use tags extras somente se código e dados do produto as suportarem.
- Não confunda `mel` com `melaço`, nem desmembre “frutas vermelhas” em palavras que alterem o significado.
- O produto pode referenciar o perfil por tag; não duplique bio, cidade, logo ou capa no produto.

## Produtores no editor do tema

O cadastro compartilhado é feito no editor do tema em **Página inicial → Módulo 3 — Quem faz o seu café**. Há até oito posições; nome preenchido ativa o perfil. Os mesmos dados alimentam a home, `/produtores/` e cartões que reconhecem a tag do produtor. Campos: nome, cidade/estado, selo, frase, biografia de 5 a 7 linhas, logo/foto quadrada, capa horizontal e link da história. A home pode mostrar resumo; a página de produtores, a biografia completa. Não deixar dados genéricos de reserva visíveis.

As imagens anexadas foram nomeadas de modo explícito: `Logo - Doceira.png` é logo Doceira; `Produtor-Doceira.png` é capa/foto de produtor; idem Grão Bão; `Logo-COOPFAM.png` é logo COOPFAM e `Produtor-COOPFAM.png` é foto/capa. Consultar pasta Design/Logos e Assets no Drive; não misturar as funções.

## Conferência após salvar

Verifique ID/nome, descrição (sem HTML literal), marca/produtor, tags exatas, SEO, peso, opções, preço, estoque, imagens e visibilidade, conforme o escopo. Reabra o cadastro após salvar e, se possível, confira a página pública. Não compre nem finalize pedidos para validar. Registre produto, campos alterados, fonte, data e resultado observado.
