# Introdução (Home)

<img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/agenda.jpg" width="300"> 

`Nobre Agenda` é um projeto desenvolvido para a disciplina de Programação Orientada a Objetos II (POO2), com o objetivo de consolidar e aplicar os conceitos aprendidos ao longo da matéria em um projeto prático.
O sistema consiste em uma agenda de contatos no ambiente Android, permitindo ao usuário:
- Adicionar novos contatos,
- Visualizar informações detalhadas de cada contato,
- Editar dados de contatos já existentes,
- Excluir contatos indesejados,
- Pesquisar contatos de maneira ordenada estabelecendo uma estratégia que possa ser, nome , telefone ou e-mail.
- Atualizar a lista de contatos na tela.

Além disso, todas as operações de banco de dados são realizadas utilizando a biblioteca Room de forma segura, garantindo a performance e fluidez do aplicativo.
Foi escolhido trabalhar com o Room porque ele já está integrado ao Android Studio, sendo baseado no SQLite, que é o sistema de banco de dados nativo do Android.
O SQLite é utilizado justamente por ser leve e adequado a aplicações móveis, que precisam de desempenho otimizado.
Com isso, utilizando o Room, é possível acessar o banco de dados tanto no emulador quanto em dispositivos físicos, pois o SQLite já está incorporado ao próprio sistema operacional Android.
Dessa forma, o Room torna-se uma solução mais viável, prática e eficiente para persistência de dados em aplicações Android.

  * Descreva em linhas gerais o que é o sistema e o que ele faz
  * Apresente uma motivação para o software desenvolvido: por que você escolheu desenvolver este software?
  * (Opcional) Coloque alguns prints das telas do sistema
DICA: Crie uma logo para seu sistema e adicione nesta seção. A imagem enriquece a identidade do sistema e a própria documentação.
# 2. Padrões de Projeto
  * Descreva cada padrão de projeto utilizado no contexto do software
  * Para cada padrão de projeto utilizado, forneça um snippet (trecho de código) que o utiliza

## * Factory
O padrão Factory foi utilizado para centralizar a criação de objetos de contato no projeto. Com ele, encapsulamos a lógica de instanciamento de um novo contato, garantindo que todos sejam criados de forma padronizada. Isso facilita futuras alterações na estrutura dos objetos, já que qualquer mudança precisa ser feita apenas na "fábrica". Além disso, esse padrão melhora a organização do código, separando a responsabilidade da criação dos objetos da lógica de exibição e interação da interface.
![image](https://github.com/user-attachments/assets/c05ae363-4164-49b9-8ef5-7c49b0ca89cb)



3. Princípios de Projeto
  * Descreva cada princípio de projeto utilizado no contexto do software
  * Para cada princípio de projeto utilizado, forneça um snippet (trecho de código) que o utiliza
4. Framework (Opcional)
  * Apresente o framework utilizado
*   Descreva por que decidiu-se utilizar tal framework
*   Apresente um trecho de código que ilustre o framework utilizado
*   Descreva vantagens e desvantagens aprendidas com a utilização do framework
5. Conclusão
* Lições aprendidas com o trabalho em termos de práticas de bons projetos de software
*   Dificuldades encontradas
6. Autores
 * Listar os nomes dos integrantes do grupo