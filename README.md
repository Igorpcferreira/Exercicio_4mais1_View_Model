# Exercício - 4+1 View Model of Architecture

<p align="center">
  <img src="assets/banner.svg" alt="Banner do exercício 4+1 View Model" width="100%" />
</p>

## Sobre

Este repositório reúne um material **claro, direto e bem apresentado** sobre o artigo **"Architectural Blueprints - The 4+1 View Model of Software Architecture"**, de **Philippe Kruchten**.

A proposta aqui foi transformar o exercício em algo que fique bonito no GitHub e, ao mesmo tempo, sirva como entrega acadêmica:

- `README.md` com as respostas organizadas
- PDF final com visual mais profissional
- Estrutura pronta para versionar e publicar

---

## Estrutura do projeto

```text
Exercicio_4mais1_View_Model/
├── README.md
├── assets/
│   ├── banner.svg
│   └── modelo_4mais1.svg
└── docs/
    └── Exercicio_4mais1_View_Model_Arquitetura.pdf
```

---

## Material em PDF

- [Abrir PDF final](docs/Exercicio_4mais1_View_Model_Arquitetura.pdf)

---

## Mapa rápido do modelo 4+1

<p align="center">
  <img src="assets/modelo_4mais1.svg" alt="Mapa visual do modelo 4+1" width="85%" />
</p>

## Quadro-resumo

| Visão | Foco principal | Stakeholders mais atendidos | Representação mais comum |
|---|---|---|---|
| **Visão Lógica** | Entender a funcionalidade do sistema | Usuários finais, clientes e analistas | Diagramas de classes, categorias de classes e estados |
| **Visão de Processo** | Mostrar execução, concorrência e sincronização | Integradores e arquitetos preocupados com desempenho | Diagramas de processos/tarefas, mensagens, RPC e eventos |
| **Visão de Desenvolvimento** | Organizar o software para construir e manter | Desenvolvedores, gerentes e configuração | Diagramas de módulos, subsistemas e camadas |
| **Visão Física** | Mapear o software para os nós de hardware | Engenheiros de sistema e operação | Diagramas de implantação/nós, enlaces e alocação |
| **Cenários (+1)** | Amarrar tudo, ilustrar e validar a arquitetura | Usuários, arquitetos, desenvolvedores e avaliadores | Cenários, scripts e diagramas de interação |

---

## Respostas do exercício

## 1. Qual é o objetivo principal do modelo 4+1 View Model?

O objetivo principal é descrever a arquitetura de software por múltiplas perspectivas, em vez de tentar colocar tudo em um único diagrama. Com isso, o modelo separa melhor as preocupações de cada stakeholder e trata, de forma mais organizada, tanto requisitos funcionais quanto não funcionais.

## 2. Por que o modelo 4+1 View Model foi considerado importante? Explique.

Ele foi importante porque resolveu um problema muito comum: arquiteturas descritas em desenhos genéricos, misturando estrutura lógica, código, execução e infraestrutura. Kruchten propõe dividir essa descrição em visões complementares, o que melhora a comunicação, reduz ambiguidades e ajuda cada público a enxergar exatamente o que precisa.

## 3. Descreva a Visão Lógica. Que tipos de diagramas podem ser utilizados para representá-la.

A Visão Lógica representa a funcionalidade que o sistema entrega aos usuários. Ela mostra as principais abstrações do domínio, normalmente como objetos ou classes, explorando conceitos como abstração, encapsulamento e herança. No artigo, ela é representada principalmente por diagramas de classes e categorias de classes. Quando necessário, também podem ser usados diagramas de estado para detalhar o comportamento interno dos objetos. Em sistemas muito orientados a dados, Kruchten cita até diagramas E-R como alternativa.

## 4. Para que serve a Visão de Desenvolvimento? Que tipos de diagramas podem ser utilizados para representá-la.

A Visão de Desenvolvimento serve para mostrar como o software é organizado no ambiente de construção e manutenção do projeto. Aqui o foco não é a execução em tempo de execução, mas sim módulos, bibliotecas, subsistemas, camadas, dependências e divisão de trabalho entre equipes. Para representá-la, usam-se diagramas de módulos, subsistemas, camadas e relações de import/export ou dependência de compilação.

## 5. O que diferencia a Visão de Processo das outras? Que tipos de diagramas podem ser utilizados para representá-la.

O grande diferencial da Visão de Processo é que ela olha para o comportamento dinâmico do sistema em execução. Enquanto a Visão Lógica fala do que o sistema é, e a de Desenvolvimento fala de como ele é organizado para ser construído, a Visão de Processo mostra concorrência, sincronização, distribuição, integridade, tolerância a falhas e desempenho. Ela pode ser representada por diagramas de processos e tarefas, destacando troca de mensagens, chamadas remotas (RPC), broadcast de eventos e comunicação entre unidades executáveis.

## 6. Explique a Visão Física. Que tipos de diagramas podem ser utilizados para representá-la.

A Visão Física explica como os elementos de software são distribuídos na infraestrutura de hardware. Ela trata de nós de processamento, comunicação entre máquinas, topologia, escalabilidade, disponibilidade e desempenho. Os diagramas mais adequados são os de implantação física, com processadores ou nós, linhas de comunicação e, quando necessário, a alocação de processos nesses nós.

## 7. Qual o papel dos Cenários (+1 View) no modelo?

Os cenários são a parte que costura as quatro visões. Eles mostram, na prática, como os elementos das demais visões trabalham juntos. No modelo, os cenários cumprem dois papéis centrais: ajudam a descobrir elementos arquiteturais durante o projeto e também servem para validar e ilustrar a arquitetura depois que ela está definida.

## 8. Por que o modelo é chamado de "4+1" e não apenas de "4 visões"?

Porque o modelo tem quatro visões principais - lógica, processo, desenvolvimento e física - e uma visão adicional formada pelos cenários. Esse +1 não é enfeite: ele existe para integrar, demonstrar e validar as outras quatro. Em outras palavras, os cenários não substituem as visões principais, mas mostram como elas funcionam em conjunto.

## 9. Quais stakeholders atendem a cada visão principal?

De forma resumida: a Visão Lógica atende principalmente usuários finais, clientes e pessoas interessadas na funcionalidade; a Visão de Processo atende arquitetos, integradores e quem precisa analisar concorrência, desempenho e disponibilidade; a Visão de Desenvolvimento atende desenvolvedores, gerentes e equipes de configuração; a Visão Física atende engenheiros de sistema, infraestrutura e implantação; já os Cenários ajudam vários públicos ao mesmo tempo, porque melhoram a compreensibilidade da arquitetura.

## 10. Qual é a fórmula aplicada por Kruchten para definir a arquitetura de software no modelo 4+1?

A fórmula apresentada no artigo é: Software architecture = {Elements, Forms, Rationale/Constraints}. A ideia é simples e forte ao mesmo tempo: arquitetura não é só uma lista de partes do sistema, mas também a forma como essas partes se relacionam e a justificativa ou restrições que sustentam essas decisões.

## 11. Como a Visão Lógica se relaciona com métodos orientados a objetos?

Ela se relaciona diretamente, porque Kruchten afirma que, quando o projeto usa uma abordagem orientada a objetos, a Visão Lógica vira basicamente o modelo de objetos do sistema. Isso significa decompor o problema em classes e objetos relevantes do domínio e representar seus relacionamentos por meio de diagramas de classes, categorias e estados.

## 12. Qual a diferença principal entre Visão de Desenvolvimento e Visão Lógica?

A diferença principal é o foco. A Visão Lógica descreve a estrutura conceitual do sistema, isto é, os elementos do domínio e seus relacionamentos para atender à funcionalidade. Já a Visão de Desenvolvimento descreve a organização do software para implementação e manutenção, ou seja, módulos, subsistemas, camadas, dependências, reaproveitamento e divisão por equipes. Em resumo: a lógica olha o problema e a solução conceitual; a de desenvolvimento olha o código e sua organização prática.

## 13. Cite os stakeholders típicos de cada visão principal.

Visão Lógica: usuário final, cliente, analista funcional. Visão de Processo: arquiteto, integrador, especialista em desempenho e disponibilidade. Visão de Desenvolvimento: desenvolvedor, gerente de projeto, configuração de software. Visão Física: engenheiro de sistemas, infraestrutura, implantação. Cenários: usuários, arquitetos, desenvolvedores e avaliadores interessados em entender como tudo se conecta.

## 14. Explique a correspondência entre a Visão Lógica e a Visão de Processo.

A correspondência entre essas duas visões acontece quando classes e objetos da Visão Lógica são mapeados para tarefas e processos da Visão de Processo. Esse mapeamento não é automático nem necessariamente um-para-um. Kruchten diz que ele depende de critérios como autonomia, persistência, subordinação e distribuição dos objetos. Na prática, a Visão Lógica mostra as abstrações; a Visão de Processo decide como essas abstrações serão executadas com concorrência e controle real.

## 15. Por que nem todas as visões são necessárias?

Porque o próprio modelo é adaptável. Kruchten afirma que visões que não agregam valor podem ser omitidas. Por exemplo, se o sistema roda em um único processador, a Visão Física pode ter pouca relevância; se existe apenas um processo, a Visão de Processo pode ser simplificada; em sistemas pequenos, a Visão Lógica e a de Desenvolvimento podem ficar tão próximas que quase se confundem. O importante é usar as visões que realmente ajudam a explicar a arquitetura.

## 16. Qual é o benefício prático do modelo 4+1 em projetos reais?

Na prática, o modelo melhora muito a comunicação arquitetural. Ele ajuda a equipe a documentar melhor, reduz mal-entendidos, organiza decisões, facilita a validação por cenários e permite que diferentes públicos analisem a arquitetura sob o ângulo mais relevante para si. Em projetos reais, isso vira clareza, alinhamento e uma base bem mais sólida para evoluir o sistema.

---

## Referência base

> KRUTCHEN, Philippe. **Architectural Blueprints - The “4+1” View Model of Software Architecture**. *IEEE Software*, v. 12, n. 6, p. 42-50, nov. 1995.

---