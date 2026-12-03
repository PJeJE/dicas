---
title: "
Trasladar documentos"
date: 2026-12-02T17:46:43-03:00
weight: 9
---

O processo de trasladação  permite ao servidor copiar peças de outros processos. É um procedimento assegurado pela lei de registros públicos (lei 6.015/73) e tem sua legalidade positivada no artigo 142, capitulo III. Sua devida utilização é assegurada pela lei 8.935/94 em seu capítulo III, art. 41.

Na Justiça Eleitoral, a tarefa **Trasladar documentos** permite que documentos já importados para alguns processos possam, a critério e por decisão do usuário, serem aproveitados em outros processos.

Exemplos de necessidades a serem contempladas com essa tarefa:
1. Necessidade de transferir as peças de um processo para outro em razão de erro do peticionante. O Advogado, por exemplo, ingressa com uma petição de um processo noutro em que a petição não tem pertinência.
2. Necessidade de trasladar peças de autos para outros em razão de questão jurídica - quando há a resolução de um incidente processual, geralmente o juiz determina o traslado do incidente ao processo principal.
3. É muito comum também nas hipóteses de desmembramento de processos.


Para isso, serão necessários os seguintes passos:

1. **Seleção do processo:** Definição do processo de origem das peças
2. **Seleção dos documentos:** Seleção das peças que serão copiadas
3. **Marcação de atualização da data de juntada:** Selecionar se a data de juntada será atualizada de acordo com o momento atual

Regras:

- Os documentos apresentados são todos os documentos aos quais o usuário tem permissão de visualização;
- O servidor pode marcar selecionando documentos específicos ou todos os documentos do processo;
- É possível pesquisar documentos pelo identificador, por período de juntada (dia inicial + dia final), pelo nome do documento e pelo tipo do documento;
- Quando for finalizado o processo de traslado com sucesso, o sistema deverá lançar o movimento **Ato ordinatório praticado - id: 11383** no processo que recebeu os documentos
- Ao finalizar, o sistema retorna para a tela inicial para seleção de outro processo, se for o caso;
- Os documentos do processo originário são mantidos intactos;
- Aos arquivos trasladados, o sistema atribuirá novos números identificadores dos documentos, embora os arquivos apontem para o mesmo conteúdo;
- Na lista de documentos, os arquivos trasladados mantém as mesmas informações dos arquivos originais: **Número**, **Origem**, **Juntado por**, **Documento**, **Tipo**, **Anexos**, **Certidão**. Apenas a informação **Juntado em** é alterado, caso o servidor responsável pelo traslado tenha assim sinalizado. Caso o documento trasladado seja do tipo **Petição inicial**, o tipo de documento é alterado para **Petição (Outras)**, código **209**.


{{% notice info %}}
A movimentação registrada no processo de destino após o traslado será dada pelo parâmetro de sistema **pje:movimento:idTrasladoDeDocumentos**
{{% /notice %}}

{{% notice info %}} 
A opção **Atualizar data de juntada?** está disponível apenas se houver o parâmetro **pje:fluxo:trasladoDocumentos:permiteAtualizarDataJuntada** com o valor **true**. Caso não esteja disponível ou o usuário opte por não atualizar a data de juntada, o sistema traslada os documentos mantendo a mesma data de juntada dos originais.
{{% /notice %}}

{{% notice info %}} 
Caso tenha sido selecionado para o traslado um tipo de documento **Petição inicial**, o sistema deverá alterar o tipo deste documento para o tipo dado pelo parâmetro de sistema **pje:documento:traslado:idPeticaoInicialTrasladada**
{{% /notice %}}




