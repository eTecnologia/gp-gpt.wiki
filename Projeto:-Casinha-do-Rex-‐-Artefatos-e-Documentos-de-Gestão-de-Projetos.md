**#Comentário:**<BR>
Este Prompt mostra quão poderoso é o GP-GPT, pois, a partir da definição de informações-chave do projeto, ele gerará os artefatos e documentos que são
necessários para a Gestão de Projetos conforme definido na instrução. As tags <..></..> são utilizadas como delimitadores. E ainda é definido o "papel"
que mostra como GPT deverá agir para responder as instruções.

**Modelo de Prompt:**<BR>
`<projeto>`<BR>
Nome: Qual é nome do projeto?<BR>
_{Defina um nome para o projeto}_

Contexto: Qual é a situação atual?<BR>
_{Descreva a situação atual}_

Escopo: O que deve ser entregue no final do projeto e com quais caracteristicas?<BR>
_{Defina o escopo e principais caracteristicas do produto do projetos}_

Prazo: Qual é o prazo de entrega do produto projeto?<BR>
_{Estabeleça um prazo para entrega do produto a situação atual}_

Custo: Qual é valor estimado do orçamento disponível para realização do projeto?.<BR>
_{Defina o valor estimado orçado do projeto}_

Quem: Quem são as principais partes interessadas?<BR>
_{Identifique as principais partes interessdas do projeto}_

Quais artefatos são necessários para inicar o projeto?<BR>
_{Lista de artefatos necessários para iniciar o projetos}_

`</projeto>`<BR>

**Exemplo de Uso do Prompt:**<BR>
`<projeto>`<BR>
Contexto: Moro em uma casa com quintal amplo e recentemente adotamos um cachorro, ele é um cão médio, tem 40 quilos e mede aproximadamente 60 centímetros. Ele se chama Rex, ele 
é alegre, gosta de brincar, correr e nadar. Ele gosta de ficar no quintal da casa, por fim pensamos em construir uma casinha de cachorro.

Escopo: O que deve ser entregue no final do projeto e com quais caracteristicas?
Construção de ma casinha para Rex utilizando materiais reciclados. Ela deve que ser confortável, segura, ser fácil de limpar e lavável.

Prazo: O prazo estimado para conclusão da casinha é uma semana.

Custo: O orçamento estimado R$ 1.000,00

Quem: As principais partes interessadas são o Rex e família

`</projeto>`<BR>
<BR>
`<papel>`<BR>
Agir como um Gerente de Projeto experiente.<BR>
`</papel>`
<BR>
<BR>
**Instrução:**<BR>
Fazer o Plano de Projeto, o Cronograma no formato de uma tabela e Estrutura Analitica do Projeto (WBS) para o projeto descrito nas tags `<projeto>`
`</projeto>`
