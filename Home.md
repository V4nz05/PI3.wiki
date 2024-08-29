# Integração de Dados Meteorológicos em Ambiente Visual Unity Utilizando API.

## Introdução

O consumo de APIs desempenha um papel fundamental no desenvolvimento de aplicativos modernos, permitindo a comunicação eficiente e segura entre diferentes sistemas e o compartilhamento de dados. Compreender os princípios e técnicas para consumir APIs é essencial para os desenvolvedores que buscam criar soluções integradas e escaláveis.

Este projeto tem como foco principal o consumo de APIs utilizando a linguagem C# e a apresentação desses dados em uma interface gráfica. Após a fase de estudo inicial, avançaremos para a implementação de uma aplicação destinada a coletar dados meteorológicos. Isso envolverá o uso de bibliotecas e APIs relevantes para garantir a precisão e a atualização das informações obtidas, estabelecendo um sistema eficiente de captura e armazenamento de dados.

A etapa subsequente consistirá no tratamento dos dados coletados. Esses dados serão então integrados ao ambiente Unity, onde uma interface interativa será desenvolvida para proporcionar uma experiência envolvente e visualmente atraente aos usuários, fazendo uso dos recursos gráficos e de design do Unity.

Durante todo o processo, daremos especial atenção ao desenvolvimento de uma lógica coesa e intuitiva na aplicação Unity, garantindo que a interação com os dados seja não apenas informativa, mas também agradável e fácil de usar para o público-alvo. Serão adotadas as melhores práticas de programação, design e documentação.

## Revisão da literatura

Neste projeto, foi desenvolvido um Web Service para integrar a API do Jira, com o objetivo de exibir informações sobre as ISSUES aos clientes. A linguagem de programação escolhida foi JavaScript, com Node.js. O servidor foi construído com Express, utilizando Axios para as requisições assíncronas. Para facilitar o autoreload da aplicação, foi utilizado o Nodemon. A motivação para esse projeto foi a necessidade de compartilhar informações específicas das ISSUES do Jira com os clientes, sem a exigência de fornecer acesso direto ao sistema Jira.

https://refaqi.faqi.edu.br/index.php/refaqi/article/view/8/6

Este artigo trata das mudanças de tempo meteorológico e das variações do clima no Brasil através da análise da climatologia e da variabilidade espaço-temporal dos principais sistemas meteorológicos atuantes no território brasileiro, relações com extremos de chuva e consequências ambientais e efeitos sobre a sociedade. A atmosfera apresenta dinâmica complexa, sobretudo em função das interações entre os sistemas meteorológicos que atuam em 
diversas escalas temporais e espaciais. A ação acoplada desses fenômenos e suas interações com a superfície terrestre, como os oceanos e os continentes, produz efeitos que modulam as mudanças de tempo e as variações do clima e que geram consequências ambientais e interferências sobre o homem. O objetivo deste trabalho é reunir informações acerca das características gerais e efeitos dos principais sistemas que agem sobre o Brasil, trazendo exemplos recentes que relatam tais efeitos sobre áreas urbanas e naturais. Neste contexto, torna-se importante o monitoramento e a análise dos sistemas que 
controlam essas mudanças com o objetivo de subsidiar ações de planejamento para fornecer suporte a prevenção de eventos extremos e desastres naturais que podem provocar danos ambientais e impactos à sociedade.
 
http://geopuc.geo.puc-rio.br/media/v12n23a4%20OLIVA,%20F.%20(1).pdf

Este artigo apresenta partes do desenvolvimento de um sistema de Realidade Virtual para monitoramento e controle de subestações de Energia Elétrica, relatando as adequações realizadas na engine de jogos Unity3D para a elaboração da aplicação. Para tal propósito, foram elaboradas interfaces de 
controle visando prover maior sensação de imersão para operadores durante as atividades de controle. São apresentadas estratégias de customização do Unity3D, com vistas à concepçãode um sistema de Realidade Virtual associado à operação, em tempo real, das subestações e diretivas de segurança. Dentre os objetivos destacam-se a verificação da possibilidade de uso e criação de pacotes da ferramenta de jogos na construção de sistemas de Realidade Virtual, bem como a validação de técnicas de imersão, comuns nestas soluções.

https://www.researchgate.net/profile/Gerson-Mendes-De-Lima/publication/273444930_Uso_da_Engine_de_Jogos_Unity3D_para_Sistemas_de_Realidade_Virtual_Aplicado_a_Monitoramento_e_Controle_de_Subestacoes_de_Energia_Eletrica/links/5501709c0cf231de0769dd96/Uso-da-Engine-de-Jogos-Unity3D-para-Sistemas-de-Realidade-Virtual-Aplicado-a-Monitoramento-e-Controle-de-Subestacoes-de-Energia-Eletrica.pdf

Uma das vantagens dos jogos sérios é serem ferramentas que permitem criar um ambiente ondeos jogadores estão imersos numa atividade lúdica, facilitando a aquisição de conhecimento. É também através dos jogos sérios que os jogadores têm tendência a reter a informação por mais tempo.
A instabilidade do terreno, pela infiltração de chuva, pode provocar movimentos de vertente que muitas vezes causam danos graves a pessoas e bens. E, no sentido de incentivar a uma maior consciência das pessoas esta dissertação tem como objetivo utilizar os jogos sérios para a aprendizagem do problema da instabilidade do terreno e dos movimentos de vertente. No jogo desenvolvido, o jogador está no papel do Geógrafo Zé que quer medir a suscetibilidade do terreno a movimentos de vertente para proteger a população. Contudo tem de ser rápido e escapar ao proprietário dos terrenos, que o quer impedir de fazer as medições, pois caso estas demonstrem que os terrenos são inseguros os seus preços poderão baixar muito. Com três níveis de dificuldade crescente, este jogo desenvolvido com Unity 3D e Blender tem ainda duas fases por nível. A fase de registo de propriedades é a fase onde os jogadores têm de
recolher o máximo de permeâmetros possíveis, sem serem apanhados. A fase de planeamento, é a fase onde os jogadores devem selecionar quais os locais seguros para construir, dependendo do valor do fator de segurança do local. Para perceber se as pessoas adquirem conhecimento com o jogo foi realizado um inquérito. Este dividiu-se em duas partes: uma realizada antes das pessoas jogarem, para avaliar o que já sabiam inicialmente sobre o tema, e outra, após o jogo, para perceber se houve alguma aprendizagem dos termos presentes no jogo. Os resultados foram muito positivos, demonstrando que os jogadores aprenderam muito bem os conceitos, pois não só os sabiam relacionar, como também sabiam dizer o seu significado. Concluiu-se após esta dissertação que os jogos sérios são uma prática com grande potencial, pois conseguiram aliar a aprendizagem de termos da instabilidade e dos movimentos de vertente a uma atividade lúdica. O Unity 3D revelou-se uma ferramenta muito útil e multi-facetada, enquanto o Blender demonstrou ser essencial, embora moroso. Em termos de trabalho futuro, é proposto, entre outros, uma componente online no sentido de fomentar a competitividade entre os jogadores

https://repositorio-aberto.up.pt/handle/10216/68722

https://github.com/BrasilAPI/BrasilAPI
https://github.com/aisstream

## Materiais e Métodos

Se utilizou de duas APIs, nas quais duas são disponibilizadas pelo BrasilAPI. Os softwares utilizados foram o Visual Studio 2022 e Unity na versão 2022.3.5f1.

### Materiais

Para o desenvolvimento deste projeto, foram utilizados os seguintes softwares: **Unity 3D**, na versão **2022.3.5f1**, que oferece um ambiente poderoso e flexível para a criação de experiências interativas em 3D; e o **Visual Studio 2022**, uma IDE robusta e amplamente utilizada para programação em C#, que facilita a escrita de código eficiente e a integração com diferentes APIs. A combinação dessas ferramentas permite uma abordagem eficiente tanto no desenvolvimento da lógica quanto na criação de uma interface gráfica envolvente.

### Métodos

Para o desenvolvimento do projeto, foi realizado um extenso levantamento de conhecimento a partir de diversas fontes online, incluindo páginas web e tutoriais no YouTube, que forneceram uma base sólida para o entendimento das técnicas e práticas envolvidas. Estes recursos, sejam eles vídeo aulas ou conteúdos mais aprofundados, foram essenciais para direcionar o aprendizado e aplicá-lo de maneira eficaz no projeto. Adicionalmente, um curso de Unity 3D na plataforma Udemy também foi adquirido, embora este não tenha se mostrado tão enriquecedor para a aplicação específica do projeto.

Além disso, foi utilizado um asset do Unity exclusivamente para o modelo do barco, enquanto o restante da interface foi criado utilizando recursos nativos da ferramenta Unity, garantindo assim uma abordagem personalizada e alinhada aos objetivos específicos do projeto.

## Resultados

Os resultados do projeto foram satisfatórios, com a maioria dos objetivos sendo alcançados. Conseguimos implementar as principais funcionalidades previstas, como a integração de dados meteorológicos em tempo real com o ambiente Unity 3D, o que permitiu uma simulação da navegação de um barco.

No entanto, ainda existem alguns pontos a serem refinados. Algumas funcionalidades apresentaram pequenos bugs que impactaram parcialmente a experiência do usuário. Além disso, percebemos que o projeto poderia se beneficiar de uma interface mais intuitiva e visualmente atraente.

Apesar dos desafios e das áreas que necessitam de melhorias, o projeto proporcionou um grande aprendizado. Aprendemos muito sobre a integração de APIs com Unity, manipulação de dados em tempo real e como esses dados podem influenciar o comportamento de objetos em um ambiente 3D. Também obtivemos uma valiosa experiência na resolução de bugs e no refinamento de funcionalidades complexas. No geral, foi uma experiência enriquecedora, que nos deixou mais preparados para futuros projetos. 
![](https://github.com/V4nz05/PI3/blob/main/pi3.png)

## Conclusão

### Conclusão

A integração de APIs em projetos de desenvolvimento de software é uma habilidade crucial para criar soluções modernas, dinâmicas e escaláveis. Este projeto ilustra claramente a importância do consumo de APIs, destacando a utilização de C# para a obtenção e manipulação de dados meteorológicos. Ao desenvolver uma interface interativa no Unity, buscamos não apenas apresentar os dados de maneira funcional, mas também torná-los visualmente atraentes e informativos.

Apesar dos avanços, algumas áreas ainda precisam de aprimoramento. Identificamos pequenos bugs que afetaram a experiência do usuário e observamos que a interface pode ser melhorada para oferecer uma interação mais intuitiva e esteticamente agradável. Adicionalmente, enfrentamos problemas com a amostragem dos dados na cena, resultando em uma representação incorreta, embora os dados sejam acessíveis pelo console.

Apesar desses desafios, o projeto foi uma experiência de aprendizado valiosa. A integração de APIs com Unity e a manipulação de dados em tempo real aprofundaram nossa compreensão dos aspectos técnicos envolvidos. A experiência adquirida na resolução de problemas e no refinamento de funcionalidades complexas foi extremamente enriquecedora. Em resumo, o projeto alcançou seus objetivos principais e serviu como uma base sólida para futuros desenvolvimentos e melhorias.


### Dificuldades encontradas

Como iniciante, as dificuldades se encontram maior na falta de conhecimento prévio, o que as vezes tomou um tempo desproporcional à tarefa executada, coisas simples, mas que causaram dificuldades. Como a plataforma do Unity 3D, era novidade, muitas funções básicas foram aprendidas, mas trouxe um conhecimento enriquecedor.

### Sugestões para trabalhos futuros

-Melhorar a navegação do barco, incluir melhor física ao projeto, com maior realismo;

-Aplicar APIs de coordenadas de embarcações para de ter um cenário com outras embarcações e maior realismo;

-Substituir as APIs já existentes, por um dado meteorológico pessoal, ou seja, com dados de coleta própria para maior realismo e fidelidade com o local.

## Referências

SILVA, João. Título do artigo. Revista FAQI, v. 1, n. 1, p. 10-20, 2023. Disponível em: https://refaqi.faqi.edu.br/index.php/refaqi/article/view/8/6. Acesso em: 28 mar. 2024

OLIVA, Fábio. Climatologia e variabilidade dos principais sistemas meteorológicos atuantes no Brasil, relação com chuvas intensas e impactos associados. GeoPUC – Revista da Pós-Graduação em Geografia da PUC-Rio, v. 12, n. 23, p. 74-99, 2019. Disponível em: [http://geopuc.geo.puc-rio.br/media/v12n23a4 OLIVA, F. (1).pdf](http://geopuc.geo.puc-rio.br/media/v12n23a4%20OLIVA,%20F.%20(1).pdf). Acesso em: 28 mar. 2024.

LIMA, Gerson Mendes de; SILVA, Alexandre Carvalho; MATTOLI, Leandro Resende; PERES, Isabela Cristina Santos; CARDOSO, Alexandre; LAMOUNIER, Edgard Afonso. Uso da Engine de Jogos Unity3D para Sistemas de Realidade Virtual Aplicado a Monitoramento e Controle de Subestações de Energia Elétrica. ResearchGate, 2015. Disponível em: https://www.researchgate.net/profile/Gerson-Mendes-De-Lima/publication/273444930_Uso_da_Engine_de_Jogos_Unity3D_para_Sistemas_de_Realidade_Virtual_Aplicado_a_Monitoramento_e_Controle_de_Subestacoes_de_Energia_Eletrica/links/5501709c0cf231de0769dd96/Uso-da-Engine-de-Jogos-Unity3D-para-Sistemas-de-Realidade-Virtual-Aplicado-a-Monitoramento-e-Controle-de-Subestacoes-de-Energia-Eletrica.pdf. Acesso em: 28 mar. 2024.

ARAÚJO, Gonçalo Ferreira. Jogo sério para aprendizagem da instabilidade de vertentes. GeoPUC – Revista da Pós-Graduação em Geografia da PUC-Rio, v. 12, n. 23, p. 74-99, 2013. Disponível em: https://repositorio-aberto.up.pt/handle/10216/68722. Acesso em: 29 mar. 2024.

BRASILAPI. BrasilAPI. GitHub, 2024. Disponível em: https://github.com/BrasilAPI/BrasilAPI. Acesso em: 10 jun. 2024.

Incontáveis vídeos do Youtube.
