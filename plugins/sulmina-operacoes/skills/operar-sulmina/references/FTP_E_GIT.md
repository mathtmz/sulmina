# FTP/FTPS, Git e publicação

## GitHub

- Repositório principal: <https://github.com/mathtmz/sulmina>; branch principal `main`.
- Clone conhecido neste Mac: `/Users/matheustomaz/work/SULMINA/sulmina-site`.
- Regra registrada no projeto: trabalhar em branch, preservar o histórico e integrar ao `main` por pull request.
- Antes de editar: verificar branch, `git status`, histórico e instruções do projeto. Nunca incluir arquivos locais `.DS_Store`, `.nuvem`, `.env`, `.ftp-netrc`, tokens, cookies, senhas, segredos ou logs privados.
- Se o clone estiver sujo, não apague, sobrescreva, esconda ou inclua mudanças alheias. Use worktree limpa a partir do remoto apropriado ou faça staging explícito somente dos arquivos da tarefa. Revise o commit antes de enviar.
- O hub de plugins fica em <https://github.com/mathtmz/sulmina-plugins>; este é um repositório diferente do tema. A fonte deste plugin foi colocada em `plugins/sulmina-operacoes/` no repositório principal a pedido do usuário.

## FTPS Nuvemshop

- Host informado: `ftp.nuvemshop.com.br`.
- Caminho local de credenciais conhecido neste Mac: `/Users/matheustomaz/work/SULMINA/.ftp-netrc`, fora do repositório. A localização pode não existir em outra máquina.
- Use FTPS explícito com TLS, login lido do arquivo de configuração somente em memória, `prot_p()` (canal de dados protegido) e modo passivo. Não exiba nem copie a senha.
- Confira antes se existe processo ou sessão FTP aberta. Uma conexão já ativa pode evitar um novo login, mas verifique a identidade e o estado antes de usá-la.
- A cópia FTP foi definida pelo usuário como base/original; ainda assim, o servidor pode ter mudanças mais recentes. Sempre baixe os arquivos remotos atuais para uma pasta temporária e compare antes de enviar. Não sobrescreva o histórico `ftp-original` nem use o backup `rollback-prelaunch-2026-11-23` como se fossem cópias atuais.
- Envie somente arquivos necessários, sem sincronização integral, `--force` ou publicação de arquivos CSS que carreguem outras mudanças locais. Se o CSS compartilhado tiver alterações paralelas, integre apenas as regras pertinentes.
- Após o envio, baixe os mesmos arquivos do servidor, compare o conteúdo e observe a página pública afetada. Registre quais arquivos diferiam, quais foram enviados e quais verificações foram realmente feitas.
- Houve uma tentativa anterior com resposta `530 Authentication failed`; não repita tentativas de senha. Se ocorrer `530`, pare e reporte. Se ocorrer `421 Maximum anonymous login limit has been reached`, pare e peça ao usuário que encerre a sessão correspondente antes de nova tentativa.
- Não faça login, envie arquivos ou altere a loja se o pedido atual não autorizar a publicação. Não peça credenciais pelo chat.

## Estado histórico e limites

O handoff de 25/11/2026 registrou comparação de 24 arquivos locais do tema com o FTP ativo como idênticos. Isso é um registro pontual, não prova o estado presente. `ftp-original` e a pasta de rollback são históricas. Diferencie no relatório: código no Git, arquivos no FTP, painel da Nuvemshop e observação da página pública.
