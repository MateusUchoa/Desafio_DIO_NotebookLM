Este repositório apresenta o desenvolvimento de um caderno temático no NotebookLM sobre finanças pessoais para iniciantes. O projeto foi realizado como parte de um desafio da DIO, com o objetivo de utilizar a Inteligência Artificial como ferramenta de aprendizagem ativa.
Durante o projeto, foram selecionadas fontes abertas e confiáveis sobre planejamento financeiro, orçamento pessoal, consumo consciente, uso responsável do crédito e formação de reserva de emergência.
Além dos conteúdos estudados, o repositório documenta os prompts testados, as respostas obtidas, as referências utilizadas, as dificuldades encontradas e os ajustes realizados para melhorar os resultados fornecidos pela IA.

Objetivo
 
Compreender os fundamentos das finanças pessoais e aprender a organizar um orçamento, controlar gastos, estabelecer metas e preparar-se financeiramente para imprevistos.

Objetivos específicos

- Compreender receitas, despesas fixas e despesas variáveis;
- Aprender a montar um orçamento pessoal;
- Identificar hábitos prejudiciais ao equilíbrio financeiro;
- Entender a importância do consumo consciente;
- Conhecer os riscos do uso inadequado do crédito;
- Compreender a função da reserva de emergência;
- Utilizar o NotebookLM para resumir e revisar conteúdos;
- Verificar as respostas da IA com base nas fontes selecionadas.

Fontes 

Videos
-https://youtu.be/k6O554uP2Kc?si=AVj53jqDdo1n8Svv
-https://youtu.be/FdTip4SdWMw?si=2e-E7rHAp-Czb1Rj
-https://youtu.be/b7usobdYpso?si=HT4nXLHUpH7khjqr
-https://youtu.be/X1UZuQ8h30o?si=msVZH8h-S0NHTaDl

Texto
-https://www.bcb.gov.br/content/cidadaniafinanceira/documentos_cidadania/Cuidando_do_seu_dinheiro_Gestao_de_Financas_Pessoais/caderno_cidadania_financeira.pdf
-https://www.gov.br/investidor/pt-br/educacional/publicacoes-educacionais/livros-cvm/livro-top-planejamento-financeiro-pessoal/@@display-file/file
-https://www.anbima.com.br/data/files/9B/54/F2/61/48B5791010999579B82BA2A8/relatorio_ANBIMA_mapa_iniciativas_educacao_financeira.pdf

ENGENHARIA_DE_PROMPTS_E_CICATRIZES

Prompt 1
Com base exclusivamente nas fontes deste caderno, explique os fundamentos das finanças pessoais para uma pessoa que está começando a organizar a vida financeira. Apresente a resposta em tópicos e indique as fontes utilizadas em cada tópico.

resposta
Para quem está iniciando a organização de sua vida financeira, os fundamentos das finanças pessoais extraídos das fontes deste caderno podem ser resumidos nos seguintes tópicos:

Autoconhecimento e Relação com o Dinheiro: Antes de lidar com os números, é preciso entender que o dinheiro é um instrumento para realizar sonhos e atender necessidades [5:33]. A organização começa com o equilíbrio entre a emoção e a razão nas escolhas, diferenciando claramente necessidades (o que é indispensável) de desejos (o que queremos, mas podemos viver sem) [5:27, 5:32]. É fundamental estar atento a vieses comportamentais, como o viés do presente, que nos faz priorizar o prazer imediato em detrimento do futuro [6:261].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Diagnóstico e Planejamento Orçamentário: É essencial utilizar ferramentas como o Balanço Patrimonial (uma "fotografia" de seus bens e dívidas) e o Orçamento ou Fluxo de Caixa (registro de ganhos e gastos) [6:225, 6:226]. O objetivo básico é manter um orçamento superavitário, onde as despesas são menores que as receitas [5:48]. Uma regra sugerida para a alocação da receita líquida é: 20% para sonhos e reservas, 65% para despesas essenciais e 15% para gastos voluntários [6:233].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Reserva de Emergência: Funciona como uma proteção para imprevistos (doenças, desemprego, reparos) [6:269, 6:270]. O montante recomendado deve cobrir entre três e seis meses das despesas correntes [6:271]. Esse valor deve ser investido em aplicações de baixo risco e alta liquidez (acesso imediato), como o Tesouro Selic ou CDBs com liquidez diária, para garantir que o dinheiro esteja disponível quando necessário [5:104, 6:272, 6:274].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Gestão de Crédito e Dívidas: O crédito deve ser visto como uma fonte adicional de recursos que não são próprios e que possuem um custo: os juros [5:16, 5:58]. Antes de contratar qualquer crédito, deve-se verificar o Custo Efetivo Total (CET), que inclui juros, taxas e impostos [5:66, 6:278]. Um índice de endividamento saudável deve estar abaixo de 30% da renda mensal para garantir a capacidade de pagamento [6:291].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

O Poder do Tempo e dos Juros Compostos: Começar a poupar cedo é um dos fatores mais controláveis para o sucesso financeiro [6:344]. Os juros compostos fazem o dinheiro crescer de forma exponencial ao longo do tempo (juros sobre juros), o que é fundamental para a formação de patrimônio e planejamento da aposentadoria [5:61, 6:205, 6:342].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Princípios de Investimento: Todo investimento deve ser analisado através do "tripé": Risco (probabilidade de perda), Liquidez (facilidade de converter em dinheiro) e Rentabilidade (retorno esperado) [5:102, 6:299]. A diversificação é a estratégia recomendada para minimizar riscos, evitando concentrar todos os recursos em um único ativo [5:109, 6:301].
Fontes: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Consumo Planejado e Consciente: O planejamento permite "consumir mais e melhor" ao eliminar desperdícios e multas por atraso [5:87]. O consumidor consciente deve pesquisar preços, negociar descontos e evitar o consumo por impulso ou movido por estratégias de marketing [5:90, 5:91]. Além disso, deve-se considerar o custo de oportunidade — o que se deixa de ganhar ou fazer ao escolher gastar o dinheiro em algo específico [5:34].
Fontes: Caderno de Educação Financeira (Banco Central).

Prompt 2
Identifique os dez conceitos financeiros mais importantes presentes nas fontes. Para cada conceito, apresente uma definição simples, um exemplo cotidiano e a referência utilizada.

resposta
Com base nas fontes fornecidas, os dez conceitos financeiros mais importantes para a organização da vida financeira são:

Orçamento (ou Fluxo de Caixa)
Definição: Ferramenta de planejamento que registra todas as receitas (ganhos) e despesas (gastos) em um período para ajudar a alcançar metas [5:39].
Exemplo: Anotar em uma planilha o salário recebido e subtrair os gastos com aluguel, luz e alimentação para saber se sobrará dinheiro no fim do mês [6:233].
Referência: Caderno de Educação Financeira (Banco Central) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Juros Compostos
Definição: Sistema onde os juros de cada período são incorporados ao capital, passando a render juros também ("juros sobre juros") [5:58].
Exemplo: Helena investiu R$ 150 mensais por 10 anos e, ao deixar o dinheiro rendendo, acumulou quase R$ 150 mil aos 60 anos, embora tenha desembolsado apenas R$ 18 mil [5:59].
Referência: Caderno de Educação Financeira (Banco Central).

Reserva de Emergência (ou Fundo de Emergência)
Definição: Reserva financeira destinada a cobrir imprevistos ou períodos de perda de renda, garantindo a segurança da família [6:260, 6:261].
Exemplo: Manter o equivalente a seis meses de despesas em uma aplicação de fácil resgate para usar caso o carro quebre ou ocorra uma demissão [6:262, 6:271].
Referência: Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar) e Caderno de Educação Financeira (Banco Central).

Troca Intertemporal
Definição: Decisão entre consumir no presente e pagar no futuro (pagando juros) ou poupar no presente para consumir no futuro (recebendo juros) [5:26, 5:30].
Exemplo: Decidir se você prefere comprar um celular hoje parcelado com juros ou esperar quatro meses para comprá-lo à vista com desconto [5:28, 5:30].
Referência: Caderno de Educação Financeira (Banco Central).

Custo de Oportunidade
Definição: Benefício que se deixa de obter ao escolher uma opção em vez de outra; o preço da renúncia [5:34, 5:35].
Exemplo: Ao usar R$ 1.000 para uma viagem imediata, o custo de oportunidade é o valor que esse dinheiro renderia se fosse investido para uma viagem maior no ano seguinte [5:36].
Referência: Caderno de Educação Financeira (Banco Central).

Necessidade versus Desejo
Definição: Necessidades são indispensáveis para a vida (alimento, moradia); desejos são vontades que trazem prazer, mas das quais podemos prescindir [5:31, 5:32].
Exemplo: Comprar arroz e feijão é uma necessidade; jantar em um restaurante de luxo é um desejo [5:31].
Referência: Caderno de Educação Financeira (Banco Central).

Crédito
Definição: Recurso obtido de terceiros que permite antecipar o consumo, mas que exige a devolução do valor acrescido de juros e encargos [5:55, 5:64].
Exemplo: Utilizar o limite do cartão de crédito para comprar uma geladeira quando não se tem o dinheiro total disponível no momento [5:55].
Referência: Caderno de Educação Financeira (Banco Central).

Balanço Patrimonial
Definição: Relatório que apresenta uma "fotografia" da situação financeira, listando bens e direitos (ativos) e dívidas (passivos) [6:216].
Exemplo: Somar o valor de mercado da sua casa e carro e subtrair o saldo devedor dos seus empréstimos para descobrir sua riqueza real (patrimônio líquido) [6:217, 6:221].
Referência: Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

Tripé dos Investimentos (Risco, Liquidez e Rentabilidade)
Definição: Três fatores fundamentais para analisar qualquer investimento: a chance de perda, a rapidez para sacar o dinheiro e o retorno esperado [5:98, 6:295].
Exemplo: A caderneta de poupança tem alta liquidez e baixo risco, mas, por isso, oferece uma rentabilidade menor que investimentos mais arriscados [5:99, 6:296].
Referência: Caderno de Educação Financeira

Prompt 3

Com base nos vídeos e materiais educativos deste caderno, seguem as análises das decisões financeiras apresentadas:
Vídeo: "Eu vou levar"
Nesta situação, um consumidor decide comprar um tênis de lançamento para a academia, embora já possua vários outros modelos

resposta
Comportamentos de Risco:
Consumo por Impulso e "Marketing de Sedução": O desejo de adquirir um lançamento para usar em uma festa, motivado pela emoção e pelo status, ignora a real necessidade [1, 5:87, 5:105].
Focar apenas na Parcela: O personagem Pedro aceita parcelar em 12 vezes por custar "menos de R$ 50", ignorando o Custo Efetivo Total (CET) e os juros embutidos [1, 5:77].
Confundir Desejo com Necessidade: Ele admite precisar de um tênis para a academia, mas o trata como algo indispensável mesmo já tendo vários [1, 5:37, 5:43].
Comportamentos Positivos:
Questionamento do Amigo: O colega exerce o papel de razão, alertando sobre o custo da impaciência (juros) e a perda do desconto de 10% para pagamento à vista [1, 5:81].
Consequências:
Comprometimento da Renda Futura: Ao final, Pedro percebe que não poderá comprar uma camisa que também desejava porque "é muita conta", reduzindo seu poder de consumo futuro [1, 5:75, 5:90].
Pagamento de Juros: O custo final do produto torna-se muito superior ao preço de mercado à vista [1, 5:74].
Alternativas:
Troca Intertemporal: Poupar o valor mensalmente por alguns meses para comprar o bem à vista com desconto, assumindo uma posição credora (recebendo juros/descontos) em vez de devedora [5:33, 5:34].
Reflexão antes da Compra: Avaliar o custo de oportunidade — o que ele deixará de comprar ou fazer ao gastar R$ 500 naquele tênis específico [5:39, 5:44].
Vídeo: "O Piano ou a Aninha"
A família enfrenta uma crise no orçamento e o pai, Vinícius, acredita que a única saída é demitir a funcionária Aninha ou vender o piano de estimação da esposa
.
Comportamentos de Risco:
Falta de Diagnóstico Detalhado: A família tentava resolver um problema estrutural com medidas extremas e isoladas, sem conhecer para onde o dinheiro realmente estava indo [2, 5:46, 5:47].
Padrão de Vida Incompatível: Gastos elevados com planos de celular pós-pagos e transporte escolar para trajetos curtos indicam um custo de vida acima da renda [2, 5:88, 6:273].
Comportamentos Positivos:
Participação da Família: Quando todos sentam para analisar as contas ("ponta do lápis"), as soluções aparecem de forma compartilhada [2, 5:58, 5:63].
Corte de Gastos Supérfluos e Desperdícios: A troca do plano de celular por um pré-pago e a decisão de levar lanche de casa atacam os gastos que não geram bem-estar essencial [2, 5:95, 5:96].
Geração de Renda Extra: A decisão de Suzana de voltar a dar aulas reforça o orçamento familiar [2, 5:96].
Consequências:
Estresse Familiar: O descontrole financeiro gera conflitos e a ameaça de perda de bens com valor sentimental (piano) ou de ajuda essencial (Aninha) [2, 5:91].
Recuperação do Equilíbrio: Após o diagnóstico, a família consegue manter o que é importante através de pequenas mudanças de hábito [2, 5:104].
Alternativas:
Orçamento Superavitário: Elaborar um planejamento onde as despesas sejam sempre menores que as receitas, permitindo a criação de uma reserva de emergência para não precisar vender bens em momentos de crise [5:55, 5:89, 6:302].
Pagar-se Primeiro: Separar uma parte da renda para projetos e reservas assim que o salário cair, antes de gastar com itens de menor prioridade [5:56, 6:255].

MINI_GUIA_ESTUDO

Prompt
Crie um miniguia de estudo com base exclusivamente nas fontes adicionadas. Organize o conteúdo nas seguintes seções: introdução, orçamento pessoal, consumo consciente, uso do crédito, reserva de emergência, primeiros passos para poupar, erros comuns, glossário e perguntas de revisão. Cite as fontes em cada seção.

Guia de estudo
Este miniguia foi elaborado para orientar seus estudos sobre os fundamentos das finanças pessoais, utilizando como base as diretrizes do Banco Central do Brasil e da CVM/Planejar presentes neste caderno.
1. Introdução
A educação financeira é o processo de desenvolver atitudes e comportamentos para administrar o dinheiro de forma a melhorar o bem-estar presente e futuro [5:4, 5:11]. O objetivo não é apenas acumular capital, mas tomar decisões autônomas e responsáveis sobre consumo, poupança e investimento, permitindo que o cidadão realize sonhos e enfrente imprevistos com segurança [5:4, 5:13].
Fontes: Caderno de Educação Financeira (BCB).
2. Orçamento Pessoal
O orçamento é a ferramenta básica para conhecer sua realidade financeira e definir prioridades [5:42, 5:43].
A Regra de Ouro: Suas despesas nunca devem ser superiores às suas receitas. O ideal é manter um orçamento superavitário [5:44, 5:50].
Etapas: Planejamento (estimar ganhos/gastos), Registro (anotação diária), Agrupamento (por categorias como alimentação e moradia) e Avaliação (ajustes corretivos) [5:45-49].
Sugestão de Alocação (CVM/Planejar): Destine 20% para sonhos e reservas, 65% para despesas essenciais e 15% para gastos voluntários [6:244].
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
3. Consumo Consciente
Consumir conscientemente significa fazer escolhas que equilibrem o prazer imediato com a saúde financeira de longo prazo e a sustentabilidade do planeta [5:92, 5:102].
Necessidade vs. Desejo: Necessidades são indispensáveis (moradia, saúde); desejos são vontades que trazem prazer, mas podem ser adiadas [5:34, 5:35].
Poder de Negociação: Pesquise preços, peça descontos para pagamentos à vista (Pix ou dinheiro) e evite o "marketing de sedução" (técnicas como preços que terminam em ,99 ou senso de urgência) [5:97, 5:100].
Fontes: Caderno de Educação Financeira (BCB).
4. Uso do Crédito
O crédito é um recurso de terceiros que permite antecipar o consumo, mas possui um custo: os juros [5:60, 5:66].
CET (Custo Efetivo Total): Antes de contratar, compare o CET, que inclui juros, taxas e impostos. Ele revela o custo real da operação [5:72, 6:295].
Endividamento Saudável: Recomenda-se que o índice de endividamento não ultrapasse 30% da sua renda mensal [6:308]. Evite o crédito rotativo (cartão e cheque especial), que possui as taxas mais altas [5:77, 6:311].
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
5. Reserva de Emergência
É o "colete salva-vidas" financeiro para situações inesperadas, como desemprego ou problemas de saúde [6:284, 6:285].
Quanto guardar: O valor deve cobrir entre três e seis meses das suas despesas mensais correntes [6:286].
Onde investir: Deve ser alocado em produtos de baixo risco e alta liquidez (acesso imediato), como o Tesouro Selic ou CDBs com liquidez diária [5:118, 6:288-290].
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
6. Primeiros Passos para Poupar
"Pague-se Primeiro": Não espere o fim do mês para ver o que sobra. Separe a quantia para poupar assim que receber sua renda [5:52, 6:243].
Metas SMART: Estabeleça objetivos específicos, mensuráveis, atingíveis, relevantes e com prazo definido [6:362, 6:363].
O Poder do Tempo: Graças aos juros compostos, começar a poupar cedo exige um esforço muito menor do que começar tarde [5:63-65, 6:355].
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
7. Erros Comuns
Procrastinar: Adiar o início do planejamento ou da poupança para a aposentadoria [6:232, 6:234].
Focar apenas na parcela: Ignorar o valor total do bem e os juros embutidos ao olhar apenas se a prestação "cabe no bolso" [1, 5:73].
Vieses Comportamentais: Como o viés do presente (priorizar o consumo hoje e ignorar o futuro) ou o viés do otimismo (subestimar riscos de imprevistos) [6:260, 6:276].
Fontes: Vídeo "Eu vou levar", Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
8. Glossário
Ativos: Bens e direitos que você possui (dinheiro, casa, investimentos) [6:239].
Passivos: Dívidas e obrigações financeiras [6:239].
Patrimônio Líquido: A diferença entre seus ativos e passivos; sua riqueza real [6:240].
Liquidez: A facilidade e rapidez com que um investimento pode ser transformado em dinheiro vivo [5:117].
Custo de Oportunidade: O que você deixa de ganhar ou fazer ao escolher uma opção em detrimento de outra [5:36, 5:39].
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).
9. Perguntas de Revisão
Qual a diferença fundamental entre uma necessidade e um desejo? [5:151]
Por que é mais vantajoso ser um "credor" do que um "devedor" em uma troca intertemporal? [5:33]
O que compõe o Custo Efetivo Total (CET) de um empréstimo? [5:72]
Quais são os três atributos do "tripé dos investimentos" e por que não é possível ter os três em nível máximo simultaneamente? [5:116-118, 6:318-319]
Fontes: Caderno de Educação Financeira (BCB) e Livro TOP Planejamento Financeiro Pessoal (CVM/Planejar).

LINK_NOTEBOOK_LM
https://notebook.google.com/notebook/66efd534-0f8e-4aa9-9b48-d24ffd51959e