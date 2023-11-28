# 1 introdução
## 1.1 Finalidade
Este documento possui como finalidade trazer questões relacionadas à implementação arquitetural do projeto controle de chaves, idealizado na disciplina Análise e Projeto de Sistemas, que possui como cliente principal a direção da escola IFPI - Campus Angical.

# ## 
## 1.2 Escopo
Este artefato documenta assuntos relacionados a visões de casos de uso e de lógica do projeto.

# 2. Visão dos Casos de Uso
![Diagrama  drawio](https://github.com/Layonel17/controle_chaves/assets/144709027/ca5bcbbc-9db3-43ec-a02f-bb9554b42049)

## 2.1 Atores de casos de uso

| Ator |Descrição|
|--    |---    |
| Coordenador     |  O coordenador autorizara o pedido de uso das chaves e cadastrar novas chaves      |
|Vigilante |    o vigilante autorizara os pedidos de uso das chaves dos usuários assim como o coordenador  |
|Professor     |O professor ira fazer o pedido de uso das chaves e também podera autorizae alunos apegarem chaves sobre responsabilidade do proprio      |
|Aluno      |  o aluno poderá entrar nesse sistema e pedir alguma chave através de alguma permissão de um professor ou supervisão de um monitor  |
## 2.2 Descrição de casos de uso
|Caso de uso        | Descrição       |
|-----|-----|
|   UC01-Registrar novas chaves  |     Registro de novas chaves ou até chaves reservas |
|    UC02-Notificação de lembrete |Notificação mandada a um usúario que esta com a posse de uma chave quando o horário de devolução estiver próximo      |
|   UC03-Notificação de confirmação     |  Notificação mandada a um usuario que fez solicitação   |
|   UCO4-Registro de chave em uso      | Confirmação de uso de uma chave ou seja a confirmação de uso do usuario     |
 ## 3 Visão Lógica  
## 3.1 Classe


![classenova drawio](https://github.com/Layonel17/controle_chaves/assets/144709027/509bd8e4-da5b-4352-92df-68395dcedcca)
)

## 3.2 Colaboração entre classes
 - O objetivo deste tópico é apresentar as principais colaborações entre as classes para executar suas funções dentro do sistema.
## 3.2.1 Cartão CRC
![printclasse](https://github.com/Layonel17/controle_chaves/assets/144709027/d176f351-cbfb-431e-90e9-4cbabc59cfa7)
## 3.2.2 Lógica das Responsabilidades
**Classe:** Posse  
**Responsabilidade:** cadastrar() - Cadastrar a posse de uma chave para um usuário.

- Criar um objeto usuário com os dados recebidos.
- Criar um objeto chave com os dados recebidos.
- Verificar se o usuário e chave existem.
- Verificar se a chave está disponível para uma nova posse.
- Verificar se o usuário tem autorização para receber a posse da chave.   
 
 **Responsabilidade:** emAberto() - Listar as chaves não devolvidas. 
- Verificar posses que estejam com data de devolução em aberto.
- Listar os dados do usuário e da chave






