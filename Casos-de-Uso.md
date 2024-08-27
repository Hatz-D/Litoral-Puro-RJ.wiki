# Casos de Uso
## Especificação de caso de uso
### Identificador: UC01
### Nome: Cadastro no website
### Atores: Usuários
### Sumário: O usuário acessa o website na página de cadastro. Nessa página, o usuário poderá inserir as suas informações pessoais, como um e-mail e senha e nome. Após submeter as informações, o usuário deverá confirmar o seu e-mail através de um link enviado ao seu e-mail.
### Pré-Condição: n/a
### Pós-Condição: O usuário será cadastrado no website
### Pontos de Inclusão: 
### Pontos de Extensão: 

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página de cadastro 3. Usuário insere as informações de cadastro 5. Usuário confirma o seu e-mail clicando no link enviado ao seu e-mail pelo sistema
### Ações do Sistema: 2. Sistema apresenta tela de cadastro e informa o processo de cadastro e informações necessárias 4. Sistema envia um e-mail ao usuário para confirmação 6. Sistema confirma criação de conta e confirmação de e-mail. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC02
### Nome: Subscrição em praias do RJ
### Atores: Usuários
### Sumário: O usuário acessa o website na página de subscrição de praias. Nessa página, o usuário poderá selecionar as praias que deseja receber notificações em relação às mudanças de balneabilidade, assim como visualizar o status atual dessas praias
### Pré-Condição: O usuário estar logado
### Pós-Condição: O usuário será subscrito nas praias selecionadas
### Pontos de Inclusão: 
### Pontos de Extensão: Visualizar status de balneabilidade de praias

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página de subscrição de praias 3. Usuário seleciona as praias que deseja receber notificações e confirma as mudanças feitas
### Ações do Sistema: 2. Sistema apresenta tela de subscrição de praias, assim como o status atual dessas praias 4. Sistema apresenta tela de mudança realizada com sucesso. Fim de caso de uso

## Fluxo Alternativo
### Ações do Ator: 1. Usuário acessa página de subscrição de praias 3. Usuário seleciona as praias que deseja receber notificações e remove aquelas que não deseja mais receber e, então, confirma as mudanças feitas
### Ações do Sistema: 2. Sistema apresenta tela de subscrição de praias, assim como o status atual dessas praias 4. Sistema apresenta tela de mudança realizada com sucesso. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC03
### Nome: Interação com o mapa de praias
### Atores: Usuários
### Sumário: O usuário acessa o website na página de interação com o mapa de praias. Nessa página, o usuário poderá visualizar o status de balneabilidade das praias do litoral do RJ através de um mapa interativo
### Pré-Condição: n/a
### Pós-Condição: n/a
### Pontos de Inclusão: 
### Pontos de Extensão: 

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página de interação com o mapa de praias 3. Usuário interage com o mapa interativo e seleciona praias para visualizar os status das praias selecionadas
### Ações do Sistema: 2. Sistema apresenta tela de interação com o mapa 4. Sistema apresenta informações relativas à praia selecionada. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC04
### Nome: Visualizar o status de balneabilidade de praias
### Atores: Usuários
### Sumário: O usuário acessa o website na página de visualização do status de praias. Nessa página, o usuário poderá visualizar o status de balneabilidade das praias do litoral do RJ através de uma lista com os nomes das praias e os municípios correspondentes
### Pré-Condição: n/a
### Pós-Condição: n/a
### Pontos de Inclusão: 
### Pontos de Extensão: 

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página de visualização do status de praias 3. Usuário busca pela praia desejada para visualizar o seu status de balneabilidade
### Ações do Sistema: 2. Sistema apresenta tela de visualização do status de praias 4. Sistema apresenta informações relativas à praia desejada. Fim de caso de uso
## Fluxo Alternativo
### Ações do Ator: 1. Usuário acessa página de visualização do status de praias 3. Usuário busca pela praia desejada para visualizar o seu status de balneabilidade
### Ações do Sistema: 2. Sistema apresenta tela de visualização do status de praias 4. Sistema apresenta uma mensagem de praia não encontrada. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC05
### Nome: Login no website
### Atores: Usuários
### Sumário: O usuário acessa o website na página de login. Nessa página, o usuário poderá inserir as suas credenciais de login, como e-mail e senha
### Pré-Condição: n/a
### Pós-Condição: O usuário é autenticado no site
### Pontos de Inclusão: 
### Pontos de Extensão: 

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página de login 3. Usuário insere as suas credenciais de acesso e clica em "enviar" 
### Ações do Sistema: 2. Sistema apresenta tela de login ao usuário 4. Sistema checa se as credenciais de acesso fornecidas são válidas. 5. Sistema apresenta tela de login realizado com sucesso. 6. Sistema redireciona o usuário à tela inicial do website. Fim de caso de uso
## Fluxo alternativo
### Ações do Ator: 1. Usuário acessa página de login 3. Usuário insere as suas credenciais de acesso e clica em "enviar" 
### Ações do Sistema: 2. Sistema apresenta tela de login ao usuário 4. Sistema checa se as credenciais de acesso fornecidas são válidas. 5. Sistema apresenta tela de falha no login. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC06
### Nome: Visualizar publicações e comentários no blog
### Atores: Usuários
### Sumário: O usuário acessa o website na página de blog. Nessa página, o usuário poderá visualizar todas as publicações e comentários feitos por outros usuários no blog
### Pré-Condição: n/a
### Pós-Condição: n/a
### Pontos de Inclusão: 
### Pontos de Extensão: 

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página do blog 3. Usuário navega através dos posts do blog e clica em um post
### Ações do Sistema: 2. Sistema apresenta tela inicial do blog ao usuário 4. Sistema apresenta o conteúdo do post ao usuário, assim como os seus comentários. Fim de caso de uso

<br>

## Especificação de caso de uso
### Identificador: UC07
### Nome: Criar publicações e comentários no blog
### Atores: Usuários
### Sumário: O usuário acessa o website na página de blog. Nessa página, o usuário poderá criar uma nova publicação ou comentar em publicações já existentes
### Pré-Condição: O usuário está logado no website
### Pós-Condição: Uma nova publicação ou comentário é adicionado ao blog
### Pontos de Inclusão: 
### Pontos de Extensão: Visualizar publicações e comentários no blog

## Fluxo Principal
### Ações do Ator: 1. Usuário acessa página do blog 3. Usuário clica para criar uma nova publicação no blog 5. Usuário insere o conteúdo do post, como texto ou imagens 6. Usuário clica em postar publicação
### Ações do Sistema: 2. Sistema apresenta tela inicial do blog ao usuário 4. Sistema apresenta tela de criação de post no blog 7. Sistema posta a publicação criada pelo usuário. 8. Sistema mostra mensagem de post criado com sucesso. Fim de caso de uso
## Fluxo Alternativo
### Ações do Ator: 1. Usuário acessa página do blog 3. Usuário navega através dos posts do blog e clica em um post 5. Usuário clica no campo de texto para publicar um comentário e digita o comentário 6. Usuário clica em publica comentário
### Ações do Sistema: 2. Sistema apresenta tela inicial do blog ao usuário 4. Sistema apresenta o conteúdo do post ao usuário, assim como os seus comentários 7. Sistema publica o comentário criado pelo usuário 8. Sistema mostra tela de comentário publicado com sucesso. Fim de caso de uso