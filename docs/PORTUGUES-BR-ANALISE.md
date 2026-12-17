# Português do Brasil — análise de localização

## Situação encontrada

A base Ship of Harkinian 9.3.1 tem um sistema de idiomas baseado em arquivos JSON carregados da pasta `lang/`. O identificador do idioma vem da configuração `Language`, e o nome apresentado no seletor vem de `language_name`.

Na árvore da versão 9.3.1 consultada, o arquivo de idioma incluído é `soh/assets/custom/lang/en_US.json`. Não encontrei um arquivo `pt_BR.json` pronto nessa versão.

## Por que não foi criado um arquivo parcial

O código de tradução procura cada chave no idioma selecionado. Quando uma chave não existe, retorna uma mensagem de erro; não há fallback automático por chave para o inglês. Um JSON parcial poderia deixar várias opções e descrições da interface exibindo erros.

Para fazer uma tradução brasileira utilizável, é necessário:
1. Copiar a estrutura completa de `en_US.json` da mesma versão 9.3.1.
2. Traduzir todos os valores de texto, preservando as chaves, tipos, placeholders, nomes de variáveis e sequências de escape.
3. Validar o JSON e comparar recursivamente as chaves e tipos com o original.
4. Empacotar o arquivo na pasta de recursos `lang/`.
5. Testar no console e revisar textos que excedem o espaço dos menus.

## Escopo

Este port não altera o sistema de idioma do Ship of Harkinian. A tradução do menu/configurações também não traduz automaticamente os diálogos originais do jogo; esses textos são outro conjunto de recursos e precisam ser tratados separadamente.

## Estado deste fork

A análise foi registrada, mas nenhum arquivo de idioma foi adicionado porque uma tradução incompleta seria enganosa. Nenhum PKG foi compilado neste trabalho.
