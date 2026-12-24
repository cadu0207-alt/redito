Redito no Mac: como instalar

1) Instalar
- Baixe o arquivo "Redito_Mac.dmg" pelo link que eu mandar e dê dois cliques nele.
- Na janela que abrir, arraste o ícone vermelho "Redito" para a pasta "Aplicativos".
- Pode fechar a janela e, no Finder, ejetar o "Redito" da barra lateral.

2) Abrir pela primeira vez (só uma vez)
O Mac vai avisar que não conseguiu verificar o app, porque ele não foi comprado na App Store. É normal.
- Abra Aplicativos e dê dois cliques no "Redito". Vai aparecer o aviso: clique em "OK" ou "Concluído" (NÃO clique em "Mover para o Lixo").
- Abra o menu da maçã > Ajustes do Sistema > Privacidade e Segurança.
- Role até o fim. Vai aparecer: "O Redito foi bloqueado...". Clique em "Abrir Mesmo Assim".
- Digite a senha do Mac (ou use o Touch ID) e clique em "Abrir Mesmo Assim" de novo.
Pronto: daqui para frente ele abre normalmente.

3) Permissões (aparecem quando você gravar a primeira vez)
- "O Redito gostaria de acessar o Microfone": clique em "Permitir".
- Para gravar o som das chamadas (Zoom, Teams, Meet), o Mac pede acesso ao áudio do sistema: clique em "Permitir".
  Se não aparecer ou você recusou sem querer: Ajustes do Sistema > Privacidade e Segurança > "Gravação de Tela e Áudio do Sistema", e ligue o "Redito" (em "Somente áudio do sistema", se existir essa parte). Depois feche e abra o app de novo.

4) Primeiro teste (1 minuto)
- No app, deixe ligado "Gravar som do computador".
- Clique em "Gravar", fale algumas frases e toque um vídeo do YouTube por uns segundos.
- Clique em "Parar" e espere a transcrição. Devem aparecer a sua fala e a do vídeo.
- Se algo der errado, tire uma foto da tela e mande para quem te passou o app.

Onde ficam as gravações: Documentos > Redito > reunioes. Nada sai do seu Mac.

Se o Mac disser que o app "está danificado": abra o app Terminal, cole a linha abaixo e aperte Enter; depois tente abrir de novo.
xattr -dr com.apple.quarantine "/Applications/Redito.app"
