# Nuvemshop, analytics e integrações

## Nuvemshop

A loja usa o tema clássico personalizado da Nuvemshop (base Morelia segundo o histórico do projeto). O painel é a fonte operacional para catálogo, preço, estoque, variações, páginas, pedidos, frete e checkout. O tema não deve duplicar gestão comercial nativa nem substituir componentes que mantêm carrinho/checkout funcionando.

Mudança de cadastro no painel e mudança de código são tarefas diferentes. Depois de salvar no painel, confira a página pública; depois de publicar código, compare primeiro os arquivos remotos e valide o comportamento. Não conclua que o fluxo do checkout foi alterado apenas por editar CSS ou JS do tema.

## Google Analytics 4

- O setup da conta/propriedade GA4 da SULMINA foi realizado com autorização do usuário na conta Google da marca.
- ID de medição anotado no contexto: `G-7YK5M4NJ28`. Reconfirme na propriedade atual antes de usar.
- O usuário autorizou configurar uma chave do Measurement Protocol na Nuvemshop. A chave/secreto **não está e não deve estar** neste plugin nem no GitHub; deve permanecer armazenada na Nuvemshop/gerenciador seguro.
- A criação da chave envolveu uma declaração de que existia aviso/consentimento adequado, confirmada pelo usuário. Reavalie a política de privacidade e consentimento vigente antes de ampliar rastreamento.
- Houve um relato posterior de que nenhuma métrica chegava ao GA4 apesar de tráfego. Portanto, não afirme que o tracking está correto ou completo com base na existência da propriedade, Measurement ID ou chave. Teste usuários em tempo real, eventos `page_view`, `view_item`, `add_to_cart`, `begin_checkout`, `purchase`, eventuais parâmetros/conversões e latência dos relatórios.
- Diferencie eventos enviados pelo navegador e pelo servidor; confira duplicidade, consentimento, timezone, moeda, domínios e checkout hospedado. Use documentação oficial atual da Google/Nuvemshop quando necessário.

## Meta Business via Nuvemshop

- O usuário autorizou integração oficial e compartilhamento dos ativos SULMINA selecionados.
- Estado descrito na confirmação da etapa final: portfólio comercial `sulmina.co`, página Facebook Sulmina, Instagram `@sulmina.co`, catálogo, conta de anúncios e novo Pixel; Lojas do Facebook e Instagram foram autorizadas a ficar ativadas. Correspondência avançada automática estava desligada naquele momento.
- A conexão foi iniciada com uma identidade Meta pessoal que o usuário confirmou como vinculada à SULMINA. Não documente nome, cookies, autenticação ou identificadores privados desnecessários.
- Confirme no painel Nuvemshop e Meta se conexão, catálogo, domínio, Pixel, eventos e lojas ainda estão ativos. Não conclua que eventos estão chegando ou que anúncios estão configurados só porque os ativos foram conectados.

## Melhorias de mensuração

Ao planejar o próximo passo, avalie: consentimento e política de privacidade, eventos essenciais do e-commerce, deduplicação browser/servidor, testes em tempo real, exclusão de tráfego interno, parâmetros de campanha/UTM, canal de aquisição, jornada de produto/carrinho/checkout e relatórios de receita. Priorize problemas de coleta antes de interpretar desempenho. Não acrescente tags de terceiros sem pedido/avaliação de impacto e configuração autorizada.
