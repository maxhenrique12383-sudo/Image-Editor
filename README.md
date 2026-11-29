IMAGEM EDITOR
-------------------

Editor de imagens simples e rápido para Windows 10 e 11. Você abre uma foto, recorta, aplica filtros, ajusta brilho, contraste e saturação, e exporta o resultado em PNG. Tudo roda direto no seu computador, sem enviar nada para a internet.

Versão: 1.0.0


FUNÇÕES DO PROGRAMA
-------------------

1) Abrir imagem
   - Clique no botão "Abrir" no topo, ou clique na área central do programa.
   - Também dá para arrastar e soltar a imagem dentro da janela.
   - Formatos aceitos: JPG, PNG e WebP.
   - Depois de abrir, o tamanho da imagem aparece no topo (por exemplo, 800 x 600px).

2) Recortar
   - Escolha a ferramenta "Recortar" na barra lateral.
   - Uma área de recorte aparece sobre a imagem. Arraste os cantos azuis para ajustar o tamanho, ou arraste o meio para mover a área.
   - O painel mostra o tamanho da área selecionada em pixels.
   - Clique em "Aplicar Recorte" para confirmar ou em "Cancelar" para desistir.
   - Funciona com mouse e também com toque na tela.

3) Filtros
   Oito filtros prontos, com miniatura de cada um:
   - Original: imagem sem filtro
   - P&B: preto e branco
   - Sépia: tom amarronzado de foto antiga
   - Vintage: sépia suave com menos contraste
   - Frio: tons azulados
   - Quente: tons alaranjados e mais brilho
   - Fade: visual desbotado, com menos contraste
   - Dramático: contraste forte
   O filtro escolhido aparece no rodapé do painel.

4) Ajustes
   Três controles deslizantes, de -100 a +100:
   - Brilho
   - Contraste
   - Saturação
   Cada controle tem um botão para resetar só ele, e existe o botão "Resetar tudo" para voltar todos os ajustes ao zero. Os ajustes funcionam junto com os filtros.

5) Exportar
   - Clique em "Exportar" no topo.
   - A imagem é salva em PNG com o nome imagem-editada.png, já com o recorte, o filtro e os ajustes aplicados.
   - O botão só aparece depois que você abre uma imagem.


RECURSOS DO APLICATIVO
----------------------

- Menu do botão direito com: Recortar, Copiar, Colar, Selecionar tudo, Recarregar e Verificar atualizações.
- Sobrepor Janelas: opção no menu do botão direito que mantém o programa sempre por cima das outras janelas.
- Tamanho da janela: abre em 1200 x 800 e não deixa diminuir abaixo de 640 x 480.
- Servidor local interno (porta 34567): o conteúdo do editor vem embutido no próprio programa.
- Atualização automática via GitHub: o programa tem suporte a verificar novas versões, mas essa opção ainda não está configurada nesta versão.
- Interface escura, feita para ficar confortável aos olhos.


COMO BAIXAR DESTE REPOSITÓRIO
-----------------------------

Os arquivos do programa foram divididos em partes com o 7-Zip, por causa do limite de 100 MB do GitHub:

   imagem-editor.7z.001
   imagem-editor.7z.002
   imagem-editor.7z.003

1. Baixe as três partes e deixe todas na mesma pasta.
2. Instale o 7-Zip (https://www.7-zip.org/), se ainda não tiver.
3. Clique com o botão direito em imagem-editor.7z.001 e escolha 7-Zip > Extrair aqui. Ele junta as três partes sozinho.


TECNOLOGIAS
-----------

- Electron (aplicativo desktop)
- HTML, CSS e JavaScript puro, com Canvas para editar as imagens
