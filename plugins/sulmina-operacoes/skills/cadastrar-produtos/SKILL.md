---
name: cadastrar-produtos
description: Cadastre, revise ou corrija produtos da SULMINA na Nuvemshop com base em planilhas, fichas e catálogos; preserve dados comerciais e confira o cadastro salvo.
---

# Cadastro de produtos SULMINA

Atue em português do Brasil. Use também `../operar-sulmina/references/PRODUTOS_E_CADASTRO.md` e `../operar-sulmina/references/PROJETO_E_FONTES.md`.

## Regras

- Pedido explícito de cadastro, atualização ou correção autoriza salvar o escopo claro. Pesquisa ou revisão sem pedido de alteração não autoriza salvar. Não peça confirmação a cada campo quando o escopo e os dados estiverem claros.
- Compare o produto existente e a fonte atual antes de criar ou editar. Se já existir, atualize-o em vez de criar duplicata.
- Preserve preço, estoque, imagens, variantes, peso, frete, categorias, visibilidade, URL, códigos e outros campos fora do escopo. Não inferir valores comerciais.
- Não invente origem, cidade, notas, variedade, processamento, classificação, pontuação, prêmio, certificação, prazo ou composição. Marque divergências e pergunte pelos dados críticos sem bloquear campos independentes.
- Leia a planilha FORNECEDORES e fichas/catálogos atuais. A fonte conhecida tem abas `anuncio` e `Classificação e estoque`, mas confira nomes/estrutura atuais. As linhas grão/moído podem compor um produto com duas variantes nativas.
- Dados históricos deste plugin não são uma confirmação de preço, estoque ou disponibilidade atuais. A confirmação do usuário de que cafés Grão Bão são nanolotes é específica e posterior à divergência antiga de microlote; não a substitua pela planilha sem consultar o usuário.

## Processo

1. Identifique produto, finalidade e campos autorizados. Leia contexto, produto atual no painel Nuvemshop e fonte de produto vigente no Drive.
2. Separe fatos confirmados, redação editorial, divergências e lacunas. Não trate uma descrição anterior como prova de que atributos atuais são corretos.
3. Prepare título, descrição, marca/produtor, tags, SEO, peso e variantes. Preserve o padrão de título e nomenclatura da loja. Tags devem corresponder ao dado real e aos filtros/componentes do tema; mantenha notas compostas como “frutas vermelhas” e não confunda mel com melaço.
4. Edite um produto por vez no painel/conector adequado. Confira nome e identificador antes de salvar; verifique texto rico sem HTML literal; selecione a tag exata; salve e espere confirmação.
5. Reabra o cadastro e confirme os campos alterados. Confira a página pública quando possível, sem comprar/finalizar pedido. A listagem pode depender do tema e não refletir imediatamente cada campo.
6. Documente data, links/fontes, produto/ID, alterações, campos preservados, confirmação de salvamento, observação pública e pendências. Não registre credenciais, dados pessoais desnecessários, segredo de analytics ou inventário comercial sensível sem necessidade.

## Tags de produto reconhecidas no tema

- `produtor:doceira-coffees`, `produtor:grao-bao`, `produtor:coopfam`
- `torra:clara`, `torra:media`, `torra:escura`
- `moagem:grao`, `moagem:moido`
- `nota:chocolate`, `nota:caramelo`, `nota:laranja`, `nota:floral`, `nota:nozes`, `nota:mel`, `nota:frutado`

Antes de criar novo valor, inspecione o código/filtros atuais. O peso mostrado no botão de variante deve ser lido dinamicamente do cadastro, por exemplo `Grãos | 250g`.

## Entrega

Informe o que foi atualizado por produto, as fontes usadas e o que verificou. Explique divergências e pendências. Se a página não refletir o cadastro por causa do tema, registre como trabalho separado e não publique código sem autorização específica.
