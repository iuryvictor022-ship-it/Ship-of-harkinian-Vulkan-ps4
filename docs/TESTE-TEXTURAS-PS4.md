# Plano de teste — texturas aprimoradas no PS4

Este checklist ajuda a validar um pacote de texturas sem confundir melhoria visual com aumento de resolução de saída. Não contém arquivos de jogo ou texturas protegidas.

## Antes de testar

- [ ] Confirmar que o port Vulkan inicia sem mods.
- [ ] Fazer uma cópia dos saves e das configurações antes de trocar mods.
- [ ] Usar um pacote no formato `.o2r` ou `.otr` cuja compatibilidade com Ship of Harkinian 9.3.1 esteja documentada.
- [ ] Não colocar arquivos ROM, `oot.o2r` ou conteúdo extraído do jogo neste repositório.

## Sequência de validação

1. Iniciar sem mods e confirmar que o jogo chega ao menu.
2. Fechar o jogo e colocar somente um mod compatível em `/data/sohvk/mods/`.
3. Iniciar novamente e ativar o mod em **Settings > Mod Menu**.
4. Verificar a mesma área antes/depois, observando texturas ausentes, objetos incorretos e travamentos.
5. Começar com MSAA 1x. Se estiver estável, testar 2x, único nível indicado como testado no README do port.
6. Manter a resolução interna em 100%; valores acima disso não foram validados pelo projeto.
7. Se ocorrer falha, remover o último mod adicionado e repetir sem ele.

## Registro do teste

Preencha para cada tentativa:

| Campo | Resultado |
| --- | --- |
| Modelo do console | |
| Firmware / versão do ambiente | |
| Versão do port | |
| Nome e versão do pacote | |
| MSAA | |
| Resolução interna | |
| O jogo iniciou? | |
| Texturas apareceram corretamente? | |
| Houve travamentos ou lentidão? | |
| Observações / logs | |

## Limites conhecidos

O teste de referência informado pelo autor foi feito em um PS4 Fat CUH-12xx com firmware 13.52. Isso não confirma compatibilidade com PS4 Slim ou com outros firmwares. O PS4 Slim entrega vídeo em até 1080p; texturas mais detalhadas podem melhorar a aparência dos materiais, mas não criam saída nativa 4K.

Este documento é um roteiro de teste. Ele não altera o renderizador nem substitui a validação em hardware real.
