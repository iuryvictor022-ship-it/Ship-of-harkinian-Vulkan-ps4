# Guia de texturas aprimoradas — PS4

Este guia registra a configuração visual recomendada para testar pacotes de texturas no port Vulkan de Ship of Harkinian. Ele não inclui arquivos do jogo nem redistribui pacotes de terceiros.

## O que já existe no projeto

O port declara suporte a mods `.o2r` e `.otr`. O desenvolvimento original foi testado com o pacote de texturas e modelos 3D de Djipi para a edição 3DS (mais de 30 arquivos). Isso é uma referência de compatibilidade do autor do port, não uma garantia de desempenho em todos os PS4.

## Perfil visual conservador

Para a primeira inicialização em um console ainda não testado:

- Mantenha a resolução interna em **100%**. O próprio README informa que valores acima de 100% ainda não foram testados.
- Comece com MSAA desligado/1x; 2x é o único nível de MSAA indicado como testado pelo projeto.
- Ative apenas um pacote de texturas por vez e confira se o jogo inicia e carrega as áreas normalmente.
- Se houver travamentos, texturas ausentes ou lentidão, desative o pacote e retorne à configuração padrão antes de testar outro.

## PS4 Slim: compatibilidade ainda não confirmada

O teste de referência publicado pelo projeto foi feito em um PS4 Fat CUH-12xx, firmware 13.52, com GoldHEN. O autor informa que testou em apenas um console e pede relatos de Slim/Pro. Portanto, não considere o funcionamento em PS4 Slim ou em outros firmwares garantido.

O PS4 Slim tem saída de vídeo de até 1080p. Texturas de maior definição podem melhorar a nitidez dos materiais, mas isso não transforma a saída do console em 4K. Resolução interna e resolução de saída são configurações diferentes.

## Arquivos de mod

O port procura mods `.o2r` ou `.otr` no diretório `/data/sohvk/mods/`, conforme o README do projeto. Arquivos compactados `.zip` não são carregados diretamente: use apenas o formato de mod compatível fornecido pelo próprio autor do pacote. Não renomeie um ZIP para `.o2r` sem que a documentação do mod confirme que ele já tem a estrutura correta.

Use somente arquivos de mod que você tenha direito de utilizar. Este repositório não deve incluir ROMs, arquivos extraídos do jogo ou pacotes de texturas de terceiros sem autorização.

## Estado deste trabalho

Esta alteração é documentação de configuração e compatibilidade. Ela não altera o renderizador, não incorpora texturas ao executável e não representa uma compilação ou teste em hardware. Uma versão instalável só pode ser considerada pronta depois de uma compilação bem-sucedida e testes no console.
