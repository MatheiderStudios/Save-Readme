# Ficha técnica do WorldMenager


## Dependências
- Multiverse-Core (Plugin obrigatório, necessário para algumas funcionalidades do plugin)
- Simple Voice Chat (Plugin opcional, caso não tenha o plugin funciona normalmente)
##

## Sobre as Chaves
- Caso um comando contenha uma chave **<>**, quer dizer que é obrigatório preencher aquele campo.
- Caso um comando contenha uma chave **[]**, quer dizer que é opcional preencher aquele campo.
##

## Comandos do Plugin
- **/wm clone <mundo> <nome>** - Permite criar um novo mundo clonando o backup de outro mundo. O ambiente `Overworld/Nether/End` e o preset `Normal/Superplano/Void` são preservados.
- **/wm config [mundo]** - Permite abrir as configurações do mundo atual ou de outro mundo convertido.
- **/wm converter [mundo]** - Permite converter o mundo atual ou outro mundo existente para ser gerenciado pelo WorldMenager. Funciona apenas em mundos que ainda não foram criados ou convertidos pelo plugin.
- **/wm criar <normal|nether|end> <normal|superplano|void> <nome>** - Permite criar mundos nos ambientes `Overworld/Nether/End`, usando os presets `Normal/Superplano/Void`.
- **/wm delete [mundo]** - Permite deletar um mundo após duas confirmações. A pasta do mundo é removida, mas o backup ZIP continua disponível.
- **/wm flags [mundo]** - Permite configurar as flags do mundo atual ou de outro mundo convertido.
- **/wm reload** - Permite recarregar configurações, linguagens e dados do plugin. Modificações no arquivo JAR exigem a reinicialização ou o recarregamento do plugin.
- **/wm reset <mundo>** - Permite restaurar o mundo escolhido para o estado do último backup, incluindo blocos, flags, whitelist e spawns.
- **/wm salvar [mundo]** - Permite salvar o estado do mundo atual ou escolhido, incluindo blocos, flags, whitelist e spawns.
- **/wm setsp** - Define a coordenada e o mundo do spawn global. Jogadores são enviados para esse local quando o respawn do mundo está desativado, quando perdem acesso pela whitelist ou quando o mundo é resetado.
- **/wm spawn** - Teleporta você para o spawn global definido pelo `/wm setsp`.
- **/wm tp <mundo>** - Permite teleportar você para o SetSpawn do mundo desejado.
- **/wm voicechat <mundo> <on|off>** - Permite `Desativar/Ativar` o Simple Voice Chat dentro de um mundo, mutando ou desmutando os jogadores daquele mundo.
- **/wm whitelist <mundo> <on|off|vip>** - Permite `Desativar/Ativar` a whitelist de um mundo. No modo `VIP`, apenas jogadores com a permissão `worldmenager.vip` podem entrar.
- **/wm whitelist <mundo> <add|remove|list> [jogador]** - Permite `Adicionar/Remover` um jogador da whitelist ou visualizar os jogadores adicionados usando `list`.
##

## Funções das Flags
- **SetSpawn** - Serve para definir o spawn daquele mundo, usado pelo `/wm tp` e pelo respawn quando ele está ativado.
- **Whitelist** - Serve para controlar quem pode entrar no mundo, escolhendo entre `Desativado/Ativado/VIP`.
- **Respawn** - Serve para `Desativar/Ativar` o respawn naquele mundo. Quando desativado, o jogador é enviado ao spawn global definido pelo `/wm setsp` ou ao mundo fallback configurado.
- **PVP** - Serve para `Desativar/Ativar` o PvP, podendo escolher entre `Desativado/Ativado/STAFF`. No modo `STAFF`, o combate é permitido entre jogadores staff.
- **VoiceChat** - Serve para `Desativar/Ativar` o Simple Voice Chat naquele mundo.
- **Dano de Queda** - Serve para `Desativar/Ativar` o dano de queda.
- **Mobs** - Serve para `Desativar/Ativar` separadamente o spawn natural de mobs `Hostis e/ou Passivos`. Comandos, ovos, spawners e plugins continuam podendo gerar mobs.
- **Quebrar blocos** - Serve para `Desativar/Ativar` a quebra de blocos.
- **Colocar blocos** - Serve para `Desativar/Ativar` a colocação de blocos.
- **Ciclo Diário** - Serve para `Desativar/Ativar` o ciclo de dia e noite. Quando desativado, o mundo permanece no horário atual.
- **Fome** - Serve para `Desativar/Ativar` a redução da barra de fome. Mesmo desativada, o jogador ainda pode comer e recuperar fome.
##

## Permissões
- **worldmenager.command** - Permite utilizar o comando principal `/wm`.
- **worldmenager.reload** - Permite utilizar o comando `/wm reload`.
- **worldmenager.config** - Permite utilizar o comando `/wm config [mundo]`.
- **worldmenager.criar** - Permite utilizar o comando `/wm criar <tipo> <preset> <nome>`.
- **worldmenager.converter** - Permite utilizar o comando `/wm converter [mundo]`.
- **worldmenager.salvar** - Permite utilizar o comando `/wm salvar [mundo]`.
- **worldmenager.tp** - Permite utilizar o comando `/wm tp <mundo>`.
- **worldmenager.spawn** - Permite utilizar o comando `/wm spawn`.
- **worldmenager.whitelist** - Permite alterar o modo da whitelist de um mundo.
- **worldmenager.whitelist.add** - Permite adicionar jogadores à whitelist.
- **worldmenager.whitelist.remove** - Permite remover jogadores da whitelist.
- **worldmenager.whitelist.list** - Permite visualizar os jogadores da whitelist.
- **worldmenager.voicechat** - Permite alterar a flag do Simple Voice Chat.
- **worldmenager.delete** - Permite utilizar o comando `/wm delete [mundo]`.
- **worldmenager.flags** - Permite utilizar o comando `/wm flags [mundo]`.
- **worldmenager.clone** - Permite utilizar o comando `/wm clone <origem> <destino>`.
- **worldmenager.reset** - Permite utilizar o comando `/wm reset <mundo>`.
- **worldmenager.setsp** - Permite utilizar o comando `/wm setsp`.
- **worldmenager.staff** - Identifica o jogador como staff para o modo de PvP `STAFF`.
- **worldmenager.vip** - Permite entrar em mundos configurados no modo `VIP`.
- **worldmenager.bypass** - Ignora as restrições de acesso e whitelist dos mundos.
##

## Observações
- Todas as permissões são aplicadas com OP.
- Jogadores com OP ignoram as flags que restringem diretamente jogadores.
- Flags globais do mundo, como `Mobs` e `Ciclo Diário`, continuam sendo aplicadas mesmo quando há jogadores com OP.
- O plugin gerencia apenas mundos criados por ele ou convertidos usando `/wm converter [mundo]`.
##
