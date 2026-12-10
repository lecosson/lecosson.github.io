<!-- guide.pt.md: translation of guide.md. Change all languages together. -->

# Green π: site.querySelectorAll — guia do usuário

<select aria-label="Language" onchange="location.href = this.value"><option value="guide.html">English</option><option value="guide.de.html">Deutsch</option><option value="guide.es.html">Español</option><option value="guide.fr.html">Français</option><option value="guide.it.html">Italiano</option><option value="guide.pl.html">Polski</option><option value="guide.ru.html">Русский</option><option value="guide.uk.html">Українська</option><option value="guide.be.html">Беларуская</option><option value="guide.pt.html" selected>Português</option><option value="guide.tr.html">Türkçe</option><option value="guide.id.html">Bahasa Indonesia</option><option value="guide.hi.html">हिन्दी</option><option value="guide.zh.html">简体中文</option><option value="guide.ko.html">한국어</option><option value="guide.ja.html">日本語</option><option value="guide.ar.html">العربية</option><option value="guide.he.html">עברית</option></select>

*As ilustrações mostram a interface em inglês.*

*Versão resumida: [quick-start.pt.md](quick-start.pt.md)*

O Green π é uma extensão do Chrome que busca em todas as páginas de um site de uma vez: por texto visível, por código-fonte HTML, por seletor CSS ou por XPath.

Chrome Web Store: [Green π: site.querySelectorAll](https://chromewebstore.google.com/detail/khcaogcjgkkfaofmoiamdoebphjpanil)

## Conteúdo

1. [Como funciona](#como-funciona)
2. [Abrir o painel](#abrir-o-painel)
3. [Visão geral do painel](#visão-geral-do-painel)
4. [Escanear um site](#escanear-um-site)
5. [Buscar](#buscar)
6. [Trabalhar com os resultados](#trabalhar-com-os-resultados)
7. [Buscar pelo menu da página](#buscar-pelo-menu-da-página)
8. [Auditoria SEO](#auditoria-seo)
9. [Relatório e exclusão de páginas salvas](#relatório-e-exclusão-de-páginas-salvas)
10. [Configurações](#configurações)
11. [Consultas úteis](#consultas-úteis)
12. [Privacidade](#privacidade)
13. [Se algo der errado](#se-algo-der-errado)

## Como funciona

![Escaneie uma vez e busque quantas vezes quiser](images/how-it-works.svg)

1. **Escanear.** A extensão lê o sitemap do site e baixa todas as páginas listadas nele.
2. **Salvar.** O HTML das páginas é salvo no navegador, no seu dispositivo.
3. **Buscar.** Cada busca verifica as páginas salvas, por isso é rápida e não carrega o site de novo.

Escaneie o site novamente quando o conteúdo dele mudar: um novo escaneamento substitui as páginas salvas.

## Abrir o painel

Clique no ícone do Green π na barra de ferramentas do Chrome. O painel lateral abre ao lado da página. Se o ícone estiver oculto, abra o menu Extensões (o ícone de quebra-cabeça) e fixe o Green π.

Por padrão, a extensão vem em inglês. Para mudar o idioma, clique no botão da engrenagem no canto do painel e escolha-o na lista **Idioma**.

Seu idioma não está na lista ou você encontrou um erro em uma tradução? Sugestões para traduzir o Green π para qualquer outro idioma são bem-vindas: escreva para [lecosson@gmail.com](mailto:lecosson@gmail.com).

O painel sempre trabalha com o site da aba ativa. Mude para outra aba e a linha **Site** muda junto.

## Visão geral do painel

![O painel lateral](images/panel.svg)

| # | Parte | Para que serve |
|---|-------|----------------|
| 1 | **Ações** | `Escanear site`, `Auditoria SEO`, `Relatório`, `Limpar log`, `Interromper` |
| 2 | **Status**, **Site**, **Último escaneamento**, **Escaneadas** | O que a extensão está fazendo, o site da aba ativa, quando ele foi escaneado e quantas páginas estão salvas |
| 3 | **Busca** | A lista de tipos de busca, o campo de consulta e o botão `Buscar` |
| 4 | Console | Mensagens de andamento, as páginas encontradas e, depois de uma busca com resultados, os botões de resultados no final |
| 5 | Configurações | O botão da engrenagem no canto |

Em um painel estreito, os controles ficam em cima e o console, embaixo. Alargue o painel e eles ficam lado a lado.

Enquanto um escaneamento ou uma busca está em andamento, os controles ficam desativados. Só `Limpar log` e `Interromper` continuam disponíveis.

## Escanear um site

1. Abra qualquer página do site.
2. Clique em **Escanear site**.

A extensão lê `https://your-site/sitemap.xml`, percorre os sitemaps aninhados e depois baixa as páginas uma a uma. A linha **Escaneadas** mostra o andamento, por exemplo `57 / 128`. O console mostra cada página e, no final, `✅ Concluído, páginas salvas: 128 / 128`.

Vale saber:

- **Só as páginas do sitemap são escaneadas.** Uma página que não está listada nele não é salva e não pode ser encontrada.
- **O HTML é salvo como o servidor o envia.** O conteúdo que o JavaScript adiciona depois, no navegador, não está incluído.
- **Um novo escaneamento substitui as páginas antigas** desse site. Se o sitemap estiver vazio ou não puder ser lido, as páginas antigas são mantidas.
- **O escaneamento é cuidadoso.** Há uma pausa entre as páginas (veja [Configurações](#configurações)). Se o site responder "requisições demais" (HTTP 429), a extensão aguarda e tenta de novo. Uma requisição sem resposta é cancelada após 30 segundos.
- **Você pode interrompê-lo.** Clique em `Interromper`. As páginas salvas até ali são mantidas.
- Sitemaps compactados (`.xml.gz`) são aceitos.

## Buscar

Escolha o tipo de busca na lista ao lado do rótulo **Busca**, digite a consulta e pressione Enter ou clique no botão `Buscar`.

![Tipos de busca](images/search-types.svg)

| Tipo | Onde a busca é feita | Exemplo de consulta | Encontra páginas em que |
|------|----------------------|---------------------|-------------------------|
| **texto** | O texto da página, sem tags | `free shipping` | o visitante vê essas palavras |
| **texto Regex** | O mesmo texto, com uma expressão regular | `\d+ items? left` | o texto corresponde ao padrão |
| **código** | O HTML bruto: tags, atributos, comentários, scripts | `gtm.js` | o HTML contém esse trecho |
| **código Regex** | O HTML bruto, com uma expressão regular | `<meta name="robots"[^>]*noindex` | o HTML corresponde ao padrão |
| **CSS** | Elementos, como em `document.querySelectorAll()` | `img:not([alt])` | pelo menos um elemento corresponde ao seletor |
| **XPath** | Elementos, com uma expressão XPath 1.0 | `//h2[not(preceding::h1)]` | a expressão seleciona pelo menos um nó |

Detalhes:

- **texto** e **código** não diferenciam maiúsculas de minúsculas: `Price` encontra `price` e `PRICE`. As expressões regulares também não diferenciam.
- **A consulta é verificada enquanto você digita.** Um seletor CSS, uma expressão XPath ou uma expressão regular com erro fica destacado em vermelho, com uma explicação, e a busca não começa.
- **A consulta permanece no campo quando você muda o tipo.** Digitou um texto e quer procurá-lo no código? É só trocar o tipo.
- **Cada página encontrada ocupa duas linhas no console**: o link e, abaixo dele, o título e o número de ocorrências entre parênteses. Um link ou título longo é cortado com reticências. Um clique no link abre a página em uma nova aba. Depois de uma busca do tipo **texto**, o link rola a página aberta até as palavras encontradas.
- **CSS e XPath podem mostrar os próprios elementos.** Trata-se de uma função experimental, veja [Recursos experimentais](#recursos-experimentais). Com ela ativada, aparece a caixa de seleção **Buscar nós** abaixo da linha de busca.
- **Mantenha o painel aberto durante a busca.** Se você o fechar, a busca é interrompida.

### Histórico de buscas

Clique no campo de consulta para ver suas consultas anteriores desse tipo de busca; comece a digitar para filtrá-las. As setas do teclado percorrem a lista e Enter escolhe.

Para remover uma consulta, clique no xis da linha dela ou destaque a linha e pressione Shift+Delete. Para remover todas, use as [Configurações](#configurações).

## Trabalhar com os resultados

Quando uma busca encontra algo, os botões de resultados aparecem no final do console, abaixo das páginas encontradas:

| Botão | O que faz |
|-------|-----------|
| `Abrir todas (N)` | Abre cada página encontrada em uma nova aba. Se forem mais de 10 páginas, pede confirmação antes. |
| `Copiar URLs` | Copia os endereços, um por linha. |
| `Copiar tabela` | Copia uma tabela: título, ocorrências, endereço. Cole em um documento ou em uma planilha e ela continua sendo uma tabela. |
| `Exportar CSV` | Baixa o arquivo `search-results.csv`. |
| `copiar nós` | Somente após uma busca com **Buscar nós** ativada: copia todos os nós encontrados de todas as páginas, um por linha. |
| `copiar resultado` | Somente após uma busca com **Pós-processamento** ativada: copia o resultado do seu código, um item por linha. |

Os botões ficam no final do console até a próxima busca, o próximo escaneamento, um clique em `Limpar log` ou a mudança para outro site.

## Recursos experimentais

Duas funções são experimentais. Ambas vêm desativadas por padrão. Ative-as em [Configurações](#configurações), na seção **Recursos experimentais**:

- **Buscar nós** — a caixa de seleção **Buscar nós** abaixo da linha de busca, somente para CSS e XPath;
- **Pós-processamento** — a caixa de seleção **Pós-processamento**, que só pode ser ativada quando **Buscar nós** estiver ativada. Desativar **Buscar nós** também desativa **Pós-processamento**.

As funções experimentais podem mudar ou ser removidas em versões futuras.

### Buscar nós

Com a caixa **Buscar nós** ativada, o console lista os elementos encontrados (nós) abaixo de cada página encontrada:

- um elemento aparece como o seu HTML, por exemplo `<a href="/about">About</a>`;
- para XPath, um atributo mostra o seu valor, por exemplo `https://example.com` para `//a/@href`, e um nó de texto mostra o seu texto;
- cada elemento ocupa uma linha; um elemento longo é cortado com reticências no console e aparece completo em `copiar nós`, `Copiar tabela` e no arquivo CSV;
- o console mostra os primeiros 10 elementos de uma página e informa quantos outros há.

**Limites — leia com atenção.** Uma busca pode encontrar um número enorme de nós (por exemplo, `div` em uma página grande), por isso a extensão mantém o resultado dentro destes limites:

- **até 1000 nós por página** — os demais nós da página não são guardados;
- **cada nó tem até 10000 caracteres** — um nó maior é cortado com reticências;
- no console, são mostrados os primeiros 10 nós de cada página, cada um cortado em 500 caracteres.

Com a caixa ativada, `Copiar tabela` e o arquivo CSV têm uma linha por nó, e os dados da página se repetem em cada linha.

### Pós-processamento

**Pós-processamento** permite escrever o seu próprio JavaScript para processar de uma vez todos os nós encontrados, depois que a busca verificou cada página. O resultado dele substitui a lista de nós.

No campo de texto, escreva somente o corpo da função. A extensão a envolve assim:

```
function postprocess(found) {
    ...your code...
}
```

`found` é uma matriz de objetos `{ url, node }`: o endereço da página e um nó encontrado nela. A matriz contém os nós de todas as páginas encontradas, na ordem das páginas. O que a função devolver (`return`) é o resultado. Um resultado que não seja uma matriz conta como um item.

Exemplos:

```
return found.map(({url, node}) => url + " " + node.outerHTML);
```

```
return [...new Set(found.map(({node}) => node.outerHTML))];
```

```
return found.map(({url}) => url);
```

O que você deve saber:

- **O código roda uma vez**, quando a busca termina, sobre os nós de todas as páginas.
- **Compare strings, não nós.** Dois nós com o mesmo HTML são dois objetos diferentes para o código, então um `Set` de nós não remove duplicatas. Use `node.outerHTML` (ou `node.value` para um atributo).
- **O resultado aparece depois da lista de páginas**: o console mostra as primeiras 10 linhas dele, e a linha `✅ Resultado do pós-processamento: N` informa o total. `copiar resultado` copia todas as linhas, até 100000 linhas de até 10000 caracteres cada.
- **Valem os mesmos limites** dos nós em **Buscar nós**: até 1000 nós por página.
- **O código é verificado enquanto você digita.** Um erro de sintaxe aparece sob o campo, e a busca não começa enquanto ele estiver lá.
- **Um erro durante a execução** (por exemplo, `found[0].node.foo.bar`) interrompe a busca e é mostrado no console.
- **O código pode rodar por no máximo 30 segundos.** Uma execução mais longa é interrompida com uma mensagem.
- **Memória.** Os nós de cada página encontrada ficam na memória até a busca terminar. Num site muito grande, com uma consulta que combina com quase todas as páginas, isso pode usar muita memória; nesse caso, use uma consulta mais restrita.
- **O código não tem acesso à rede.** Ele roda numa página separada da extensão, sem acesso à internet nem ao site.

## Buscar pelo menu da página

![Busca pelo menu de contexto da página](images/context-menu.svg)

Clique com o botão direito em uma página de um site escaneado:

| Clique com o botão direito em | Item do menu | O que é buscado |
|-------------------------------|--------------|-----------------|
| Um texto selecionado | `Buscar "…" neste site` | O texto, como busca do tipo **texto** |
| Um link | `Buscar páginas com link para cá` | O endereço do link, como busca do tipo **código** |
| Uma imagem | `Buscar páginas com esta imagem` | O endereço da imagem, como busca do tipo **código** |

O painel abre, o tipo de busca e a consulta são preenchidos e a busca começa. Para um link que leva ao mesmo site, só o caminho é buscado (`/about`), porque o mesmo link pode ser escrito no HTML de formas diferentes.

## Auditoria SEO

Prima **Auditoria SEO** para verificar de uma só vez todas as páginas analisadas do site atual à procura de problemas comuns. Nada é descarregado: a auditoria lê as páginas guardadas pela última análise.

A consola mostra uma linha por verificação com o número de páginas que têm o problema:

- o título está em falta, vazio ou tem mais de 60 caracteres;
- a meta descrição está em falta ou vazia;
- não há cabeçalho H1 ou há mais de um;
- a página está fechada à indexação (noindex);
- falta o link canonical, o idioma da página (`html lang`) ou a meta tag viewport;
- imagens sem texto alt, links sem texto, recursos carregados por `http://`.

O botão `mostrar páginas` numa linha executa a pesquisa habitual desse problema: as páginas aparecem na consola, onde os botões no fim permitem abri-las, copiá-las ou exportá-las. A consulta da verificação é colocada no campo de pesquisa, para que veja como funciona e a possa alterar.

## Relatório e exclusão de páginas salvas

Clique em **Relatório** para ver todos os sites salvos: o endereço, o número de páginas e a data do último escaneamento.

Cada linha começa com o botão `✕ Excluir`. Ele exclui do seu dispositivo as páginas salvas daquele site.

## Configurações

O botão da engrenagem no canto do painel abre as configurações:

- **Idioma**: o idioma do painel, dos itens do menu da página e deste guia quando ele é aberto pelo painel. O padrão é o inglês.
- **Pausa entre páginas durante o escaneamento (ms)**: a pausa entre as páginas. O padrão é 100. Aumente esse valor se o site for lento ou começar a recusar requisições.
- **Avisar quando o escaneamento terminar**: mostra uma notificação do sistema ao final do escaneamento. O Chrome pede sua permissão uma única vez, quando você ativa a opção.
- **Ocultar a mensagem de boas-vindas**: o guia rápido deixa de ser exibido no console quando o painel é aberto. O botão **Não mostrar esta mensagem novamente**, abaixo do guia rápido, faz o mesmo.
- **Histórico de buscas**: o botão `Limpar` remove todas as consultas memorizadas.
- **Recursos experimentais** — as chaves para [Buscar nós e Pós-processamento](#recursos-experimentais). Ambas vêm desativadas por padrão.
- Links para este guia, para a Política de privacidade e para a lista de mudanças.

## Consultas úteis

**Conteúdo**

| Tarefa | Tipo | Consulta |
|--------|------|----------|
| Páginas que citam o nome antigo de um produto | texto | `Old Name` |
| Páginas com um número de telefone em qualquer formato | texto Regex | `\+?\d[\d\s().-]{8,}\d` |
| Páginas com um "lorem ipsum" esquecido por engano | texto | `lorem ipsum` |

**SEO**

| Tarefa | Tipo | Consulta |
|--------|------|----------|
| Imagens sem texto alternativo | CSS | `img:not([alt])` |
| Páginas fechadas para indexação | CSS | `meta[name="robots"][content*="noindex"]` |
| Páginas com mais de um h1 | XPath | `//h1[2]` |
| Páginas em que um h2 aparece antes de qualquer h1 | XPath | `//h2[not(preceding::h1)]` |
| Links que abrem em uma nova aba sem `rel` | CSS | `a[target="_blank"]:not([rel])` |

**Desenvolvimento e testes**

| Tarefa | Tipo | Consulta |
|--------|------|----------|
| Páginas que carregam um script | código | `analytics.js` |
| Páginas que ainda usam uma classe CSS antiga | CSS | `.old-banner` |
| Páginas com estilos inline | CSS | `[style]` |
| Páginas com link para uma página | código | `/old-page` |
| Formulários sem action | CSS | `form:not([action])` |

## Privacidade

As páginas salvas, o histórico de buscas e as configurações ficam guardados apenas no seu navegador. A extensão não tem servidor e não envia nada para lugar nenhum: ela só baixa as páginas do site que você escaneia.

Detalhes: [Política de privacidade](https://lecosson.github.io/001-green-pi-policy/) (em inglês). O que há de novo em cada versão: [Novidades](https://lecosson.github.io/002-green-pi-changes/) (em inglês).

## Se algo der errado

| O que você vê | O que fazer |
|---------------|-------------|
| `Não há páginas escaneadas deste site, faça o escaneamento primeiro.` | Clique em `Escanear site` e busque de novo. |
| `❌ Falha ao carregar: HTTP 404` logo após o início do escaneamento | O site não tem `/sitemap.xml`. Por enquanto, um site assim não pode ser escaneado. |
| `Nada para escanear, as páginas salvas anteriormente foram mantidas` | O sitemap não tem páginas. |
| Uma página existe, mas nunca é encontrada | Ela não está no sitemap, ou o conteúdo dela é adicionado por JavaScript. |
| A linha **Site** está vazia | A aba ativa não é um site (por exemplo, é uma página de configurações do navegador). Abra uma página do site. |
| O campo de consulta está vermelho | O seletor, a expressão ou o padrão tem um erro: leia a mensagem abaixo do campo. |
| `⚠ Ocupado: …` | Outra operação está em andamento. Aguarde o término dela ou clique em `Interromper`. |
| Muitas linhas `⚠ HTTP 429` durante um escaneamento | O site limita as requisições. Aumente a pausa em [Configurações](#configurações) e escaneie de novo. |
| `❌ Falha no código de pós-processamento: …` | O código tem um erro. A mensagem mostra qual. Corrija o código e busque de novo. |
| `❌ O código de pós-processamento executou por mais de 30 s e foi interrompido` | O código roda tempo demais, geralmente um laço que nunca termina. Simplifique-o. |
| A caixa **Pós-processamento** nas configurações está cinza | Ative primeiro **Buscar nós**. |
