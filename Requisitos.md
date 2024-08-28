# Requisitos
## Funcionais
* O usuário poderá se cadastrar e realizar o login no website;
* O sistema deverá coletar o status de balneabilidade das praias do litoral do Rio de Janeiro;
* O sistema deverá atualizar o status de balneabilidade das praias do litoral do RJ de acordo com as suas mudanças;
* O sistema deverá armazenar o status de balneabilidade das praias do litoral do RJ de forma persistente;
* O sistema deverá notificar os usuários por e-mail em relação a mudanças nos status de balneabilidade das praias cadastradas por eles;
* O usuário poderá se subscrever em praias desejadas para receber notificações em relação a mudanças nos status de balneabilidade dessas praias;
* O usuário poderá realizar mudanças em suas preferências no website;
* O sistema deverá disponibilizar uma interface com o usuário através de um website;
* O sistema deverá disponibilizar um mapa interativo do Rio de Janeiro e suas praias com os respectivos status de balneabilidade;
* O sistema deverá disponibilizar os status de balneabilidade das praias do Rio de Janeiro;
* O sistema deverá disponibilizar um blog para interação com os usuários;
* O sistema deverá permitir que os usuários publiquem posts no blog;
* O sistema deverá permitir que os usuários publiquem comentários no blog;

## Não Funcionais
* O sistema deverá apresentar alta disponibilidade;
* O sistema deverá ser construído baseado em uma arquitetura de microsserviços;
* O sistema deverá possuir um desempenho bom em tempo de resposta;
* O sistema deverá possuir princípios de segurança de dados e autenticação;
* O sistema deverá possuir uma usabilidade clara e simples;
* Os microsserviços do sistema deverão se comunicar através de APIs;

### Observação
Não há problema em os serviços compartilharem o mesmo servidor de banco de dados físico. O problema ocorre quando os serviços compartilham o mesmo esquema ou a leitura e a gravação para o mesmo conjunto de tabelas de banco de dados.
