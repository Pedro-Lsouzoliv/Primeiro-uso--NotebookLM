# Primeiro-uso--NotebookLM
Atividade de exploração do notebookLM proposta no bootcamp da  DIO em parceria com a Accenture 

O tema escolhido para explorar com o Notebook LM foi análise de Redes Funcionais Cerebrais, com foco na sincronização por Mothifs. Escolhi esse tema pois a metodologia de análise de redes utilizando Mothifs foi defendida por meu orientador na Universidade e eu acabei utilizando, mesmo que de forma mais implicita, por meio de softwares presentes no laboratório e é um tema fora do óbvio de ser abordado. O estudo de redes Funcionais Cerebrais é um dos campos de conhecimento que utiliza como base a Teoria dos Grafos e as  Redes complexas e são importantes de serem estudadas para entender o funcionamento do cérebro. A partir desse conhecimento,  o estudo se da a partir da transformação das ondas de EEG em grafos e em como eles variam no tempo, o que pode fornecer hipóteses sobre como as diferentes regiôes do cérebro estão se comunicando entre si e sobre diferentes efeitos e condições.Alguns dos expemplos de investigação dessa área partem desde integração com sistemas de reconhecimento de movimentos com deep learning, estudos sobre reações do cérebro afetados com diferentes patologias e até mesmo sobre como cérebro se comporta mediante diferentes cargas cognitivas.

As fontes utilizadas foram:
1- https://ppgfis.ufba.br/sites/ppgfis.ufba.br/files/tese_-_eslaine_santos_e_santos_-_verso_final.pdf
2- https://ppgfis.ufba.br/sites/ppgfis.ufba.br/files/d176-if-ufba.pdf
3- https://www.sciencedirect.com/science/article/abs/pii/S0378437115006275

Prompts e respostas obtidas 

  PROMPT 1 - Faça uma relação da teoria dos grafos e da sincronização por mothifs. Busque dentro desse contexto, qual é o principal foco da metodologia do Mothif e qual sua principal vantagem sobre outros tipos de análise de EEG e de redes funcionais cerebrais
RESPOSTA 1(Eu resumi algumas coisas): "Principal Foco da Metodologia de Motifs: O foco principal desta metodologia é a decomposição das formas de onda do EEG em sequências de pequenos padrões pré-definidos, denominados motifs (como aclives, declives, picos ou valas)
 O método busca:
1 Contabilizar a ocorrência simultânea desses padrões entre duas séries temporais, transformando dados brutos em vetores de motifs

2 Estimar a defasagem temporal (tempo de atraso) para a qual ocorre a sincronização máxima entre os eletrodos

3 Determinar a causalidade, identificando não apenas se duas áreas estão conectadas, mas qual delas precede a outra na troca de informação"

COMENTÁRIO: O Notebook LM, além de dizer o que o método dos mothifs faz, também apresentou algumas vantagens sobre outros modelos, como Detecção de direcionanalidade, Eficiência computacional, consideração de Lags e filtragem de volume de condução de forma razoavelmente detalhada, mostrando que o modelo seguiu bem o prompt utilizado. Meu objetivo foi realmente fazer um pequeno resumo e é útil para relembrar conceitos básicos sobre o que é utilizado na metodologia explorada

  PROMPT 2 - Com base nos arquivos, você sabe algo sobre o Grau médio da REA e como ele pode agregar nas pesquisas?
 RESPOSTA 2 (levemente resumida): "As fontes destacam que este índice é uma ferramenta poderosa para quantificar mudanças no estado funcional do cérebro:
 
1 Diferenciação de Estados Mentais e Estímulos: Foi demonstrado que o grau médio da REA consegue distinguir estatisticamente entre o estado de repouso (baseline) e o processamento de estímulos afetivos (imagens agradáveis, neutras ou desagradáveis) em indivíduos saudáveis

2 Identificação de Padrões Patológicos: Nas pesquisas sobre dor crônica, o grau médio serviu para mostrar que pacientes com essa condição processam informações afetivas de forma anormal. Enquanto em pessoas saudáveis o grau médio da rede mudava conforme o tipo de imagem vista, nos pacientes com dor crônica essa resposta era ausente ou alterada, indicando uma rigidez funcional ou processamento atípico

3 Resumo da Dinâmica Temporal: Ele agrega valor ao permitir que pesquisadores transformem uma série complexa de redes que mudam a cada milissegundo (TVG) em um valor único e informativo que descreve a "força" da rede como um todo, facilitando comparações estatísticas entre grupos

4 Validação de Modelos Computacionais: O grau médio é utilizado para validar o Modelo de Interação Preferencial. Ao comparar o grau médio e a distribuição de pesos de uma REA gerada por dados reais de EEG com os de uma REA simulada, os pesquisadores podem usar métricas como o DRMS (Distância Quadrática Média) para verificar se o modelo matemático descreve fielmente a realidade biológica

5 Sensibilidade Fisiológica: Diferente de medidas estáticas, o grau médio da REA é sensível à topologia da rede; por exemplo, ele tende a ser maior em regiões onde o volume de condução é mais forte (arestas com atraso zero) e diminui quando filtros de tempo de atraso são aplicados para isolar conexões puramente fisiológicas"

COMENTÁRIO: Nesse caso, o prompt que eu fiz foi para analisar se dentro dos documentos em pdf fornecidos continham informações que convergiam com a pesquisa que eu realizei e se o NotebookLM descreveria algo que era coerente. Para minha satisfação, o resultado foi o esperado, uma vez que o Grau médio da REA foi um dos principais índices estudados na minha Iniciação Científica e foi utilizado justamente por ser muito prático para realizar análises estatísticas entre grupos.


