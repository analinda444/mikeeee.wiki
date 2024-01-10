# 1. Introdução
## 1.1 Finalidade
Este documento possui como finalidade a elucidação de questões relacionadas ao controle do fluxo de chaves dos laboratórios do IFPI campus Angical.

## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![image](https://github.com/analinda444/mikeeee/assets/144691385/5625ac4d-80a1-4a47-afe1-3e3066682b2e)

## 2.1 Atores de Casos de Uso
| Ator  | Descrição  |
| ------------- | ------------- |
| Monitor | manter o fluxo das chaves |
| Professor | registrar posse das chaves e a visualizar |
| Coordenador | registras alunos autorizados |
| Guarda | registrar posse das chaves |

## 2.2 Descrições de Casos de Uso
| Casos de uso  | Descrição  |
| ------------- | ------------- |
| UC01 - Levar chaves para casa | Registrar advertência para a pessoa |
| UC02 - Registrar  fluxo | Registrar quem está com as chaves |
| UC03 - Manter usuários | Criar, alterar ou deletar usuários |
| UC04 - Autorizações | Registrar autorizações |
| UC05 - Transferir posse | Registrar novo portador das chaves |

# 3. Visão Lógica
## 3.1 Classe
![image](https://github.com/analinda444/mikeeee/assets/146192742/100441ea-7beb-4ca5-9784-bfc620ea0a26)

## 3.2 Colaboração entre classes
* O objetivo deste tópico é apresentar as principais colaborações entre as classes
## 3.2.1 Cartão CRC
![image](https://github.com/analinda444/mikeeee/assets/144691385/bbf1a744-62dd-4298-a22f-4bc9eafcdfa3)
## 3.2.2 Lógica das Responsabilidades
**Classe:** Posse

**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.
* Criar um objeto usuário com os dados repassados.
* Criar um objeto chave com os dados repassados.
* Verificar se o usuário existe
* Verificar se a chave existe
* Verificar autorização do usuário para a posse da chave
* Verificar se a chave está disponível

**Responsabilidade**: emaberto() - Listar as chaves não devolvidas.
* Verificar quais chaves estão disponíveis 
* Verificar as posses sem data de devolução
* Listar posses em abertos

**Responsabilidade:** retirar() - Tirar posse.
* Verificar usuários com posse de chave.

**Responsabilidade:** notificar() - Notificar modificações.
* Verificar chaves disponíveis
* Verificar as posses das chaves
* Notificar modificações na posse das chaves

**Responsabilidade:** transferir() - Transferir posse de chaves
* Verificar a posse das chaves
* Transferir a posse das chaves entre usuários distintos

**Responsabilidade:** pesquisar() - Pesquisar posses.
* Verificar chaves disponíveis
* Verificar as posses das chaves
* Listar usuários e as chaves que estão em sua posse

