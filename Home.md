# Bookmarklets Oito
Manual para utilização e criação de Bookmarklets para captura de processos em Tribunais de Justiça.
***
## Bookmarklet
Um bookmarklet é um pequeno programa em **JavaScript** que é armazenado como uma URL nos Favoritos.
**DICA**: Se sua barra de favoritos estiver **oculta**, tente a combinação **Ctrl + Shift + B**.
***
## Como criar
1. Adicione qualquer página aos favoritos (**Ctrl + D**).
2. Clique com o botão direito no favorito criado e em **Editar**.
3. Substitua a **URL** pelo código desejado.
4. Renomeie seu favorito e salve.
***
## Como usar
Para utilizar, basta clicar no botão favoritado na página que deseja executar o código.
***
### PROJUDI
Para ser usado no sistema PROJUDI será necessário utilizar o código no console. O código irá apenas copiar a página atual, para copiar a próxima será necessário manualmente clicar na próxima página e executar o código novamente.
> Para acessar o console basta apertar a tecla F12 na página que você deseja, buscar a aba de console no menu e colar o código. 
> Você pode apertar a tecla direcional para cima e enter no console para rodar o último código executado.
***
## Desenvolvimento
A função de Inspencionar Elementos do navegador permite verificar o código que produz aquela página web. Utilizando essa ferramenta, é possível descobrir quais elementos específicos no código são responsáveis pela produção de determinada informação. Ou seja, descobrir quais elementos produzem o número do processo desejado. E usando um código em javascript, é possível filtrar os valores de cada um desses elementos e retornar uma lista deles.

Em situações onde é necessário copiar um grande número de páginas é possível fazer um script que interage com certos gatilhos, por exemplo, clicar no botão de próxima página numa lista. Criando um loop com as duas funções fará com que você passe por todas as páginas e retorne todos os processos encontrados.

Utilizei Bookmarklets, uma vez que funcionam na maioria dos navegadores e são extremamente simples de utilizar, sem necessidade de ferramentas externas. Porém, Bookmarklets não permitem comentários, portanto, não foi possível explicar no código acima.
Seguem os códigos comentados (funcionam apenas no console do navegador: F12).