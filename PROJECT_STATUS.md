# Estado do projeto — VampirosDoPactoRubro

Data da revisão: 2026-12-08

## ANTES
Criação de vampiros, familiares e lobo noturno com receitas, eventos e scripts locais que não estavam registrados no repositório remoto.

## AGORA
38 arquivos publicados na branch de checkpoint via cópia independente dos arquivos locais, sem tocar no repositório compartilhado Mods/. 29 imagens e 24 XMLs verificados.

## DEPOIS
Testar o familiar e o lobo em Idle/Walk; depois elaborar modelos próprios, comportamento noturno e feedback visual das cartas.

## Regras permanentes
- Preservar saves; testar só em campanha descartável.
- Antes de editar: fazer inventário, conferir diferença com o checkpoint e guardar backup.
- Depois de editar: verificar XML, caminhos, modelos, imagens, conteúdo versionado e logs.
- Alterações de mapa 3D = repouso, movimento e reações; habilidades/som de combate = interface de cartas.
- Publicar mudanças em branches experimentais primeiro, nunca afirmar integração in-game sem teste real.
- Encerrar Thea 2 após os testes, deixando o executável fechado.


## Balanceamento dos eventos e cartas iniciais — 2026-12-08
### ANTES
Derictor começava por carta UseCost=2 e UnlockCost=2 no domínio Magia; recrutamento raro por evento 30% desde turno 29 e exigência de noite.
### AGORA (candidato)
Carta UnlockCost=12, UseCost=5, Magia (relacionado a Horz e Nyia; não existe domínio Sombra separado no código). Evento noturno reduzido para rolagem de 12%, mantendo turno mínimo 29.
### DEPOIS
Confirmar carta, domínio, exigência de noite e exclusividade de personagem; eventos de rituais/forja dependentes de recursos não devem ficar aleatórios.


### Ajuste do custo de desbloqueio (conferência visual)
- God Points observados no perfil: 2. Derictor passa a UnlockCost 2 e UseCost 5, domínio Magia. Chance de recrutamento noturno 12%, a partir do turno 29.
- Teste da carta por Horz/Nyia ainda pendente.
