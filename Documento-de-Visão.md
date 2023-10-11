# 1.Introdução
## 1.1 Propósito
Este documento tem como objetivo definir e organizar as características sobre o desenvolvimento da solução Controle de Chaves.
## 1.2 Escopo
Este projeto tem como finalidade suprir a necessidade de controle e gerenciamento de chaves do Instituto Federal do Piauí Campus Angical.

A direção busca uma solução em software para substituir um sistema previamente implementado, sendo que, deve possuir como característica fundamental a confiabilidade.

O software, a ser implementado, deve monitorar o fluxo da posse das chaves.
## 1.3 Visão geral
Este documento descreve os detalhes sobre as características do software Escola X a ser desenvolvido, especificando os problemas que estimularam a criação dessa solução em software. O documento é dividido da seguinte maneira: inicialmente é especificado qual problema motivou o desenvolvimento da solução, em seguida as partes interessadas são descritas, e por fim todos os recursos, restrições e requisitos do produto são apresentados.
# 2. Posição
## 2.1 Oportunidade de Negócios
## 2.2 Instrução do problema
| **O problema seria** | **A dificuldade no controle das informações quanto à vida acadêmica dos alunos** |
| ------------- | ------------- |
| **Que afeta**  | Servidores e alunos  |
| **Cujo impacto é**  | Atrasar aulas, perca de chaves, não ter limpeza, trocar de fechadura, não saber quem está com a chave  |
|**E uma boa solução seria**| Sistema de cadastro e controle de informações dos alunos |
## 2.3 Instrução de posição do produto
| **Para** | **o corpo docente e responsáveis** |
| ------------- | ------------- |
|**Que** | Necessitam de uma ferramenta para o controle da posse de chaves  |
| **O(a)**  | Controle de Chaves é uma aplicação web  |
| **Que**  |  Faz o controle e acompanhamento da posse de chaves |
|**Diferente do**| Método manual de registrar os portadores das chaves no papel |
|**Nosso produto**| É um alternativa gratuita e funcional para o problema existente. |
# 3. Descrições da parte interessada e do usuário

## 3.1 Resumo da parte interessada
| **Nome** | **Descrição** |**Responsabilidade** |
| ------------- | ------------- |------------- |
| **Equipe de desenvolvimento**  | Estudantes do Instituto Federal do Piauí Campus Angical da disciplina de APS  | Desenvolver e Implementar o software.  |
| **Equipe de Gestão de Projeto**  | Estudantes do Instituto Federal do Piauí Campus Angical da disciplina de APS  | Gerir o desenvolvimento do produto identificando o problema e apontando caminhos e soluções.  |
|**Clientes**| Centro de Ensino Médio do IFPI Campus Angical | Disponibilizar dados sobre a posse das chaves  |

## 3.2 Principais necessidades da parte interessada
| **Necessidade** | **Prioridade** |**Interesses** |**Solução atual** |**Solução proposta** |
| ------------- | ------------- |------------- |------------- |------------- |
| Identificar a posse da chaves  | Alta  | Manter o controle da posse de chaves dentro do Campus  | Método manual, registrando no papel  | No software, mostrar as pessoas que estão com as chaves |
| Transferir a posse de chaves  | Alta  | Passar a posse das chaves para outra pessoa  | Ir até a pessoa e ter que avisar o guarda que outra pessoa vai devolver as chaves | No software, marcar a pessoa para quem está repassando a chave |
|Autorizar a posse de chaves| Alta | Autorizar alguém a poder pegar uma ou mais chaves | Autorização verbal ou escrita | No software, o monitor ou o professor ter a opção de marcar alguém para pegar a chave e até quando essa pessoa poderá pegar |

# 4 Visão geral do produto
## Perspectiva do produto
O sistema irá oferecer uma maneira informatizada e eficiente de controlar a entrada, saída e fluxo das chaves dentro e fora da instituição. As chaves são catalogadas no software; os guardas, faxineiros, professores e monitores podem marcar como "chave pega" na chave em que deteve; no final do período de aulas o guarda responsável marca se foi lhe entrege todas as chaves que foram pegas; caso não foram-lhe entreges, no próprio software diz quem foi a última pessoa a pegar a chave.