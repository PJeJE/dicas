---
title: "
Trasladas documentos"
date: 2026-12-02T17:46:43-03:00
weight: 9
---

O processo de trasladação é assegurado pela lei de registros públicos (lei 6.015/73) e tem sua legalidade positivada no artigo 142, capitulo III. Sua devida utilização é assegurada pela lei 8.935/94 em seu capítulo III, art. 41.

Na Justiça Eleitoral, a tarefa **Trasladar documentos** permite que documentos já importados para alguns processos possam, a critério e por decisão do usuário, serem aproveitados em outros processos.

Exemplos de necessidades a serem contempladas com essa tarefa:
1. Necessidade de transferir as peças de um processo para outro em razão de erro do peticionante. O Advogado, por exemplo, ingressa com uma petição de um processo noutro em que a petição não tem pertinência.
2. Necessidade de trasladar peças de autos para outros em razão de questão jurídica - quando há a resolução de um incidente processual, geralmente o juiz determina o traslado do incidente ao processo principal.
3. É muito comum também nas hipóteses de desmembramento de processos.


Na Justiça Eleitoral, a tarefa **Trasladar documentos**, disponível a partir das tarefas de análise, permite ao servidor copiar peças de outros processos. 

Para isso, serão necessários os seguintes passos:

1. **Seleção do processo:** Definição do processo de origem das peças
2. **Seleção dos documentos:** Seleção das peças que serão copiadas
3. **Marcação de atualização da data de juntada:** Selecionar se a data de juntada será atualizada de acordo com o momento atual


- Os documentos apresentados são todos os documentos em que o usuário tem permissão de visualização;
- O servidor pode marcar selecionando documentos específicos ou todos os documentos do processo;
- É possível pesquisar documentos pelo ID, por período de juntada (dia inicial + dia final), por pessoa responsável pela juntada, pelo nome do documento e pelo tipo do documento;
- Uma vez selecionados os documentos o sistema deve voltar para a tela inicial para seleção de outro processo se for o caso;
- Quando for finalizado o processo de traslado com sucesso, o sistema deverá lançar o movimento **Ato ordinatório praticado - id: 11383** no processo que recebeu os documentos
- Os documentos do processo originário deverão ser mantidos intactos;



A movimentação será dada pelo parâmetro de sistema **pje:movimento:idTrasladoDeDocumentos**
 
A opção **Atualizar data de juntada?** está disponível apenas se houver o parâmetro **pje:fluxo:trasladoDocumentos:permiteAtualizarDataJuntada** com o valor true

Caso tenha sido selecionado para o traslado um tipo de documento **Petição inicial**, o sistema deverá alterar o tipo deste documento para o tipo dado pelo parâmetro de sistema **pje:documento:traslado:idPeticaoInicialTrasladada**


6 - Para os arquivos trasladado, o sistema deverá gerar novos números de ID, embora os arquivos apontem para o mesmo arquivo binário;
7 - No grid de documentos, os arquivos do processo devem manter a integridade das informações: Número, Origem, Juntado em, Juntado por, Documento, Tipo, Anexos, Certidão. Exceto para o documento trasladado que seja do tipo petição inicial. Nesse caso o tipo do documento deverá ser tratado e apresentado com outro nome, para que seja passível de ser excluído de forma lógica;
8 - Após a execução da tarefa o processo(originário) deverá tramitar no fluxo e sair da tarefa. 
