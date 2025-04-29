# Introdução

<img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/agenda.jpg" width="300"> 

`Nobre Agenda` é um projeto desenvolvido para a disciplina de Programação Orientada a Objetos II (POO2), com o objetivo de consolidar e aplicar os conceitos aprendidos ao longo da matéria em um projeto prático.
O sistema consiste em uma agenda de contatos no ambiente Android, permitindo ao usuário:

- **Adicionar** novos contatos,
- **Visualizar** informações detalhadas de cada contato,
- **Editar** dados de contatos já existentes,
- **Excluir** contatos indesejados,
- **Pesquisar** contatos de maneira ordenada estabelecendo uma estratégia que possa ser, nome , telefone ou e-mail.
- **Atualizar** a lista de contatos na tela.

<p align="center">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/Main.png" height="300">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/visualizar.png" height="300">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/editar.png" height="300">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/Delete.png" height="300">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/pesquisaRecarregar.png" height="300">
</p>


A escolha pelo desenvolvimento de uma agenda de contatos foi motivada pela intenção de criar um software simples mas completo, abordando tópicos como:

- **Persistência de Dados (Room Persistence Library):** Todas as operações de banco de dados são realizadas utilizando a biblioteca Room de forma segura, garantindo a performance e fluidez do aplicativo. Foi escolhido trabalhar com o Room porque ele já está integrado ao Android Studio, sendo baseado no SQLite, que é o sistema de banco de dados nativo do Android. O SQLite é utilizado justamente por ser leve e adequado a aplicações móveis, que precisam de desempenho otimizado. Com isso, utilizando o Room, é possível acessar o banco de dados tanto no emulador quanto em dispositivos físicos, pois o SQLite já está incorporado ao próprio sistema operacional Android. Dessa forma, o Room torna-se uma solução mais viável, prática e eficiente para persistência de dados em aplicações Android

- **Padrões de Projetos:** Utilizados pois são soluções prontas e testadas para problemas que acontecem com frequência no desenvolvimento de software. Eles não são códigos prontos, mas modelos de como organizar códigos para deixar ele mais organizado, mais fácil de entender, mais fácil de manter e evoluir, mais reutilizável e menos propenso a erros

- **Estrutura em Camadas (MVC - Model-View-Controller):** Essa estrutura é capaz de manter o código mais organizado em camadas e separando eles em responsabilidades:

    * **Model:** Responsável pela representação dos dados e pela lógica de negócio
    * **View:** Responsável pela interface gráfica, exibindo as informações para o usuário e capturando suas interações
    * **Controller:** Responsável por fazer a ponte entre a View e o Model, coordenando o fluxo de dados e ações do sistema

Embora, na prática, tenha sido utilizada principalmente a separação entre Model e View (MV), o sistema foi projetado de forma a integrar também o acesso a dados (DAO) e o Banco de Dados, seguindo a ideia de responsabilidade única do princípio de projeto. Essa abordagem garante uma melhor organização do projeto, e se houver atualizações, facilitando a manutenção, a evolução e a escalabilidade.

<p align="center">
   <img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/camadas.png" height="300">
</p>

- **Gerenciamento de Threads (usando ExecutorService):** Threads, de forma geral, funcionam como linhas de execução independentes, permitindo que múltiplas tarefas sejam realizadas simultaneamente. Se mal gerenciadas, podem causar problemas como travamentos, consumo excessivo de memória e o erro conhecido como ANR (Application Not Responding).  Para evitar isso, é considerado uma boa prática executar tarefas longas (como serviços no banco de dados) em threads de background. É justamente para isso que o ExecutorService é utilizado, ele permite gerenciar essas threads de forma segura e eficiente, garantindo que operações mais pesadas não afetem a fluidez da interface do usuário.

- **Interação com o Usuário (AlertDialog, ListView):** O aplicativo oferece uma interface simples e funcional utilizando ListView para exibição dos contatos em formato de lista. Já as interações de feedback com o usuário, como confirmações ou alertas de erro, são feitas por meio de AlertDialogs, garantindo uma comunicação direta e intuitiva durante o uso.

- **Validações e Tratamento de Erros:** Foram implementadas validações para garantir que os dados inseridos estejam corretos, como verificação de campos vazios, formato de telefone e e-mail. 

```java

    private static boolean isNullOrEmpty(String string){
        return string == null || string.isEmpty();
    }

    private static boolean validaTelefone(String telefone){
        //(##)9####-####
        int qtd = telefone.length();
        return qtd != 14 || telefone.charAt(4) != '9';
    }

    private static boolean validaEmail(String email){
        //o patterns verifica se o email é no formato exemplo@dominio.com
        //é uma classe que valida padrões comuns tipo o email
        return Patterns.EMAIL_ADDRESS.matcher(email).matches();
    }

```

# Padrões de Projeto

## Factory
O padrão Factory foi utilizado para centralizar a criação de objetos de contato no projeto. Com ele, encapsulamos a lógica de instanciamento de um novo contato, garantindo que todos sejam criados de forma padronizada. Isso facilita futuras alterações na estrutura dos objetos, já que qualquer mudança precisa ser feita apenas na "fábrica". Além disso, esse padrão melhora a organização do código, separando a responsabilidade da criação dos objetos da lógica de exibição e interação da interface.

```java
public class ContatoFactory {

    public enum ResultadoCriacao {
        NOME_INVALIDO,
        TELEFONE_INVALIDO,
        EMAIL_INVALIDO,
        SUCESSO
    }

    public static ResultadoCriacao criarContato(String nome, String telefone, String email,
        BancoDados bd, Runnable callback) {

        if (isNullOrEmpty(nome) || isNullOrEmpty(telefone) || isNullOrEmpty(email)){
            return ResultadoCriacao.NOME_INVALIDO;
        } else if (validaTelefone(telefone)) {
            return ResultadoCriacao.TELEFONE_INVALIDO;
        } else if (!validaEmail(email)) {
            return ResultadoCriacao.EMAIL_INVALIDO;
        } else {
            Contato novoContato = new Contato(nome, telefone, email);

            Executors.newSingleThreadExecutor().execute(() -> {
                bd.contatoDAO().addContato(novoContato);

                if (callback != null) {
                    callback.run();
                }
            });

            return ResultadoCriacao.SUCESSO;
        }
    }

    private static boolean isNullOrEmpty(String string){
        return string == null || string.isEmpty();
    }

    private static boolean validaTelefone(String telefone){
        int qtd = telefone.length();
        return qtd != 14 || telefone.charAt(4) != '9';
    }

    private static boolean validaEmail(String email){
        return Patterns.EMAIL_ADDRESS.matcher(email).matches();
    }
}
```


## Adapter
O padrão Adapter foi utilizado no projeto para **adaptar a lista de objetos do tipo `Contato` e transformá-los em itens visuais para exibição na interface**, especificamente na `ListView`. Através de um `ContatoAdapter` customizado, conseguimos criar um layout personalizado para cada item da lista, tornando possível controlar como cada nome, telefone e email é exibido. Essa separação entre dados e apresentação melhora a legibilidade e manutenibilidade do código, além de seguir o princípio de responsabilidade única. Esse padrão é essencial em projetos Android que trabalham com listas dinâmicas e bancos de dados.

```java
public class ContatoAdapter extends ArrayAdapter<Contato> {

    public ContatoAdapter(Context context, List<Contato> contatos) {
        super(context, 0, contatos);
    }

    @Override
    public View getView(int position, View convertView, ViewGroup parent) {
        Contato contato = getItem(position);

        if (convertView == null) {
            convertView = LayoutInflater.from(getContext())
                .inflate(R.layout.item_contato, parent, false);
        }

        TextView nome = convertView.findViewById(R.id.textNome);
        TextView telefone = convertView.findViewById(R.id.textTelefone);
        TextView email = convertView.findViewById(R.id.textEmail);

        nome.setText(contato.getNome());
        telefone.setText(contato.getTelefone());
        email.setText(contato.getEmail());

        return convertView;
    }
}
```


## Strategy
O padrão Strategy foi utilizado no projeto para **definir uma forma flexível de buscar contatos na agenda**. Atualmente, foi implementada apenas a busca por nome, através da estratégia `BuscarPorNome`, mas o sistema já está estruturado para receber outras estratégias de busca no futuro (como por telefone ou email). Cada lógica de busca é encapsulada em uma classe que implementa a interface `BuscaStrategy`. Essa organização permite que novas formas de busca sejam adicionadas sem alterar o funcionamento das existentes, seguindo o **Open/Closed Principle** e facilitando a expansão e manutenção do projeto.
```java
// Interface da estratégia
public interface BuscaStrategy {
    List<Contato> buscar(List<Contato> contatos, String termo);
}
```

```java
// Estratégia concreta: busca por nome
public class BuscarPorNome implements BuscaStrategy {

    @Override
    public List<Contato> buscar(List<Contato> contatos, String termo) {
        List<Contato> resultado = new ArrayList<>();
        for (Contato contato : contatos) {
            if (contato.getNome().toLowerCase().contains(termo.toLowerCase())) {
                resultado.add(contato);
            }
        }
        return resultado;
    }
}
```

* _Descreva cada padrão de projeto utilizado no contexto do software_
  _* Para cada padrão de projeto utilizado, forneça um snippet (trecho de código) que o utiliza_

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