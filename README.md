# Omarchy One Dark para T3 Code

Tema independente para o T3 Code no desktop e na web, com variantes clara e escura no mesmo arquivo.

![Omarchy One Dark no T3 Code, aparência escura](screenshots/dark.png)

![Omarchy One Dark no T3 Code, aparência clara](screenshots/light.png)

As mensagens têm a borda esquerda reta, azul para quem escreve e dourada para o assistente, com a cor desvanecendo do topo até o fim da mensagem. A barra lateral destaca a conversa ativa, e o fundo pontilhado é discreto. A caixa de entrada ganha um contorno azul ao receber foco. Blocos de código têm cabeçalhos separados.

Subagentes em execução se destacam dos que já terminaram no chat, na faixa acima da caixa de entrada, no painel Subagents e na contagem da barra lateral:

| Estado | Aparência |
|---|---|
| Executando | Fundo e barra ciano; no chat, também uma etiqueta com o estado |
| Precisa de você | Fundo e barra dourados |
| Na fila | Dourado bem fraco |
| Falhou | Fundo e barra vermelhos |
| Concluído | Sem fundo, só um traço verde fino |

Três subagentes em execução e um concluído, nas aparências escura e clara:

![Subagentes em execução e concluídos, aparência escura](screenshots/subagents-dark.png)

![Subagentes em execução e concluídos, aparência clara](screenshots/subagents-light.png)

O T3 Code não oferece seletores estáveis para subagentes, então uma atualização do app pode exigir ajustes nessa parte. Feito para a versão 0.1.17-nightly.20261217.6360.

## Instalação

1. Baixe [omarchy-one-dark.json](https://raw.githubusercontent.com/naeliofreires/t3-code-omarchy-one-dark/main/omarchy-one-dark.json).
2. Copie o arquivo para a pasta de temas do T3 Code, normalmente `~/.t3/userdata/themes/`. Se já existir um arquivo com esse nome, faça uma cópia de segurança antes de substituí-lo.
3. Abra as configurações do T3 Code, entre em **Appearance** e selecione **Omarchy One Dark**.

O T3 Code usa a variante correspondente à aparência configurada. Para voltar ao tema anterior, selecione-o novamente em **Appearance**.

## Uso com um agente do T3 Code

Você também pode pedir ao agente para aplicar o arquivo baixado. Ajuste o caminho se o arquivo estiver em outra pasta.

> Leia `~/Downloads/omarchy-one-dark.json` e aplique o tema no T3 Code com o identificador `omarchy-one-dark`. Mantenha minha preferência de aparência clara ou escura e confirme qual tema ficou ativo.
