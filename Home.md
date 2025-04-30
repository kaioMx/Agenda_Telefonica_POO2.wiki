# Introdução

<img src="https://github.com/kaioMx/Agenda_Telefonica_POO2/blob/main/img/agenda.jpg" width="300"> 

[Baixe aqui o App](https://github.com/kaioMx/Agenda_Telefonica_POO2/releases/tag/0.0.1)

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

- **Gerenciamento de Threads (usando ExecutorService):** Threads, de forma geral, funcionam como linhas de execução independentes, permitindo que múltiplas tarefas sejam realizadas simultaneamente. Se mal gerenciadas, podem causar problemas como travamentos, consumo excessivo de memória e o erro conhecido como ANR (Application Not Responding).  Para evitar isso, é considerado uma boa prática executar tarefas longas (como serviços no banco de dados) em threads de background. É justamente para isso que o ExecutorService é utilizado, ele permite gerenciar essas threads de forma segura e eficiente, garantindo que operações mais pesadas não afetem a fluidez da interface do usuário

- **Interação com o Usuário (AlertDialog, ListView):** O aplicativo oferece uma interface simples e funcional utilizando ListView para exibição dos contatos em formato de lista. Já as interações de feedback com o usuário, como confirmações ou alertas de erro, são feitas por meio de AlertDialogs, garantindo uma comunicação direta e intuitiva durante o uso

- **Validações e Tratamento de Erros:** Foram implementadas validações para garantir que os dados inseridos estejam corretos, como verificação de campos vazios, formato de telefone e e-mail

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

Durante o desenvolvimento deste projeto, foram aplicados padrões de projeto para garantir uma melhor organização do código. O uso de padrões proporciona maior clareza na estrutura do código, além de permitir que diferentes partes do sistema evoluam de forma independente e sustentável. A seguir, são descritos os principais padrões de projeto adotados e sua aplicação prática dentro do sistema.

## DAO (Data Access Object)

O padrão DAO é responsável por encapsular o acesso ao banco de dados, fornecendo métodos de inserção, atualização, exclusão e consulta de contatos de forma segura e desacoplada. Além de organiza o código, facilita manutenção, protege o acesso ao banco, e separa responsabilidades (segue o princípio de responsabilidade única).

```java

@Dao
public interface ContatoDAO {

    @Insert
    void addContato(Contato contato);

    @Update
    void atualizarContato(Contato contato);

    @Delete
    void excluirContato(Contato contato);

    @Query("SELECT * FROM Contato WHERE id = :id")
    Contato buscarPorId(int id);

    @Query("SELECT * FROM Contato")
    List<Contato> bucarTodosContatos();

    @Query("SELECT * FROM Contato WHERE email = :email")
    List<Contato> buscarPorEmail(String email);

    @Query("SELECT * FROM Contato WHERE telefone = :telefone")
    List<Contato> buscarPorTelefone(String telefone);

    @Query("SELECT * FROM Contato WHERE nome = :nome")
    List<Contato> buscarPorNome(String nome);

}

```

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
## Builder

O Builder é um padrão de projeto criacional, servindo para construir objetos complexos passo a passo, sem precisar criar vários construtores ou deixar o código confuso. Em vez de passar diversos parâmetros dentro do construtor ou criar várias versões do objeto, o Builder permite montar o objeto configurando cada parte separadamente. Portanto na aplicação, o Builder está sendo utilizado na construção dos objetos `AlertDialog`, permitindo configurar e exibir as mensagens de alerta de forma clara e fluente, sem a necessidade de múltiplos construtores. Essa abordagem facilita a leitura do código e a criação de diferentes tipos de `AlertDialogs` com flexibilidade.

```java

public class MensagemBuilder {

    public static void mostrarAlerta(Context context, String mensagem) {
        new AlertDialog.Builder(context)
                .setMessage(mensagem)
                .setPositiveButton("OK", (dialog, which) -> dialog.dismiss())
                .show();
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

## Singleton

O padrão Singleton garante que exista apenas uma única instância de uma classe durante todo o ciclo de vida da aplicação, controlando seu acesso de forma global. No projeto, o Singleton foi aplicado à classe `BancoDados`, assegurando que apenas uma instância do banco de dados seja criada. Essa abordagem evita a criação redundante de conexões com o Room, economiza memória, previne conflitos de acesso concorrente e melhora o desempenho geral do aplicativo. A criação e o gerenciamento da instância são controlados pelo método `getInstance(Context context)`, enquanto o método `getBancoDados()` disponibiliza a instância para o restante do sistema de forma segura e eficiente.

```java

public class Singleton {

    private static Singleton singleton;
    private BancoDados bancoDados;

    private Singleton(Context context){
        bancoDados = Room.databaseBuilder(context, BancoDados.class, "agenda").build();
    }

    public static synchronized Singleton getInstance(Context context){
        if (singleton == null)
            singleton = new Singleton(context);
        return singleton;
    }

    public BancoDados getBancoDados(){
        return bancoDados;
    }

}

```
Em suma, o Singleton basicamente faz esse processo:

```
[ App pede o banco ]
        ↓
[ Singleton verifica: já existe? ]
        ↓
[ Se não → cria ]
[ Se sim  → devolve a instância existente ]
        ↓
[ App usa o banco ]

```

# Princípios de Projeto

Princípios de Projeto são regras e boas práticas que ajudam a escrever um código mais limpo, organizado, reutilizável e fácil de manter. Eles servem como guias de arquitetura e estruturação para que um sistema seja bem construído desde o início, evitando problemas como código confuso, difícil de testar, cheio de repetições ou difícil de evoluir.

## S - Single Responsability Principle

Cada classe no projeto possui uma única responsabilidade clara. Por exemplo, o Adapter é responsável apenas por exibir os dados na interface; a classe DAO trata exclusivamente da comunicação com o banco de dados; e as Activities são responsáveis apenas pela lógica de interação com o usuário. Isso facilita a manutenção e a escalabilidade do código, já que cada parte tem uma função bem definida e isolada.

No projeto, aplicamos esse princípio separando as responsabilidades de forma clara:

- A `MainActivity` é responsável apenas pela **interface e interação do usuário**.
- A lógica de busca foi isolada em classes que implementam a interface `BuscaStrategy`.
- A manipulação dos dados da lista (exibição) ficou com o `ContatoAdapter`.

A seguir, um exemplo de aplicação do SRP:

```java
// MainActivity: responsabilidade de controlar a tela principal
public class MainActivity extends AppCompatActivity {
    private EditText campoBusca;
    private ListView listaContatos;
    private ContatoAdapter adapter;
    private List<Contato> contatos;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        campoBusca = findViewById(R.id.editTextSearch);
        listaContatos = findViewById(R.id.listaContatos);

        contatos = ContatoRepository.getContatos(); // Simulação de repositório
        adapter = new ContatoAdapter(this, contatos);
        listaContatos.setAdapter(adapter);
    }
}
```

## O - Open/Closed Principle
O projeto é estruturado de forma que as classes estão abertas para extensão, mas fechadas para modificação. Por exemplo, a lógica de ordenação de contatos pode ser facilmente estendida com diferentes estratégias, sem alterar o código existente do Adapter. Isso é possível porque usamos abstrações (como interfaces) que permitem adicionar novas funcionalidades sem quebrar as já implementadas.

```java
// Interface de busca (abstração)
public interface BuscaStrategy {
    List<Contato> buscar(List<Contato> contato, String termo);
}

// Implementação concreta: busca por nome
public class BuscarPorNome implements BuscaStrategy {
    @Override
    public List<Contato> buscar(List<Contato> contato, String termo) {
        List<Contato> resultado = new ArrayList<>();
        for (Contato contatos : contato) {
            if (contatos.getNome().toLowerCase().contains(termo.toLowerCase())) {
                resultado.add(contatos);
            }
        }
        return resultado;
    }
}

// Outra possível implementação: busca por telefone
public class BuscarPorTelefone implements BuscaStrategy {
    @Override
    public List<Contato> buscar(List<Contato> contato, String termo) {
        List<Contato> resultado = new ArrayList<>();
        for (Contato contatos : contato) {
            if (contatos.getTelefone().contains(termo)) {
                resultado.add(contatos);
            }
        }
        return resultado;
    }
}
```
## D - Dependency Inversion Principle

O Princípio da Inversão de Dependência é um dos princípios do SOLID, e diz que "Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações.", ou seja, em vez de uma classe depender diretamente de outra implementação concreta, ela deve depender de uma interface (ou abstração), isso facilita testes, manutenção e troca de componentes sem quebrar o sistema.


O Dependency Inversion Principle foi aplicado no projeto tanto no mecanismo de buscas quanto no acesso a dados.
Na busca de contatos, o sistema depende da abstração BuscaStrategy, permitindo alternar entre diferentes estratégias sem impactar a lógica principal.

```java

public interface BuscaStrategy {
    List<Contato> buscar(List<Contato> contato, String termo);
}

```

No acesso ao banco, a classe `BancoDados` interage apenas com a interface `ContatoDAO`, enquanto a implementação concreta (`ContatoDAO_Impl`) é gerada automaticamente pelo Room, mantendo a separação entre abstração e implementação. `ContatoDAO_Impl` é uma classe gerada automaticamente pelo Room (a biblioteca de persistência do Android) em tempo de compilação. Ela usa @Dao para marcar a interface `ContatoDAO`, define métodos anotados com @Insert, @Update, @Delete, @Query, o Room lê a interface `ContatoDAO` e gera uma implementação real que conecta o código com o banco de dados `SQLite`.

```java

@Database(entities = {Contato.class}, version = 1)
public abstract class BancoDados extends RoomDatabase {
    public abstract ContatoDAO contatoDAO();
}

@Dao
public interface ContatoDAO {

    @Insert
    void addContato(Contato contato);

    @Update
    void atualizarContato(Contato contato);

    @Delete
    void excluirContato(Contato contato);

    @Query("SELECT * FROM Contato WHERE id = :id")
    Contato buscarPorId(int id);

    @Query("SELECT * FROM Contato")
    List<Contato> bucarTodosContatos();

    @Query("SELECT * FROM Contato WHERE email = :email")
    List<Contato> buscarPorEmail(String email);

    @Query("SELECT * FROM Contato WHERE telefone = :telefone")
    List<Contato> buscarPorTelefone(String telefone);

    @Query("SELECT * FROM Contato WHERE nome = :nome")
    List<Contato> buscarPorNome(String nome);

}

```

Essa abordagem reforça o baixo acoplamento e aumenta a flexibilidade e a testabilidade do sistema.


# Conclusão

O desenvolvimento deste projeto permitiu colocar em prática diversos conceitos essenciais de programação orientada a objetos, com foco na aplicação de boas práticas de projeto, estrutura em camadas (MVC) e uso de padrões e princípios de projeto. Ao longo dessa jornada, foram aprendidas diversas lições, tais como:

- Separação de responsabilidades (com o padrão MVC) é fundamental para manter o código organizado, escalável e fácil de manter
- Padrões de projeto não são apenas teóricos, eles ajudam de forma concreta a estruturar melhor o código e resolver problemas recorrentes com soluções reutilizáveis
- A importância de usar abstrações, como interfaces, para evitar acoplamento entre camadas e permitir mudanças futuras com o mínimo de impacto
- Gerenciar threads corretamente, como ExecutorService que foi essencial para garantir a fluidez da interface e evitar erros
- O uso de Room que simplificou bastante o acesso ao banco de dados, e mostrou como DAO + Singleton facilitam a persistência e controle de dados

Embora o projeto tenha sido concluído com sucesso e tenha proporcionado uma rica experiência prática, algumas dificuldades foram encontradas ao longo do processo, exigindo atenção extra e aprendizado contínuo. Algumas das dificuldades foram:

- Configuração correta do Room e do Banco de Dados:

  * Inicialmente, houve dificuldades em lidar com o erro `"Cannot access database on the main thread"`, exigindo o uso do `ExecutorService` para realizar operações de banco em background, respeitando as boas práticas do Android

  * Compreender a necessidade do `Singleton` para gerenciar a instância única do banco (`BancoDados`) também foi um desafio, no que se refere a implementação do padrão.

- Gerenciamento de Threads e Atualização de UI:

  * Garantir que as operações de banco fossem feitas em segundo plano (background thread), mas que os componentes da interface (como `AlertDialog` e `ListView`) fossem atualizados apenas na thread principal, exigiu atenção especial no uso correto do `Handler` e do `runOnUiThread`. 

  * Erros como `Can't create handler inside thread` surgiram, exigindo entendimento mais profundo sobre o ciclo de vida das threads no Android.

- Uma das principais dificuldades foi pensar na combinação de padrões de projeto que realmente tivessem uma sinergia funcional dentro da proposta da aplicação. Não bastava apenas aplicar os padrões isoladamente — o desafio maior foi garantir que eles conversassem entre si de forma harmônica, respeitando os princípios de coesão, responsabilidade única e flexibilidade de extensão. Isso exigiu uma visão mais estratégica do design do sistema, indo além da implementação técnica, e buscando uma estrutura que fosse escalável e fácil de manter.



No geral, as dificuldades encontradas decorreram principalmente da falta de familiaridade inicial com padrões de projeto, estruturas e recursos específicos do Android. No entanto, ao longo do desenvolvimento, esses obstáculos serviram como oportunidade de aprendizado prático. Com isso, foi possível aprofundar o conhecimento em princípios e padrões de projeto, gerenciamento de threads e manipulação de banco de dados com Room. O projeto, portanto, não apenas resultou em uma aplicação funcional, mas também proporcionou uma base sólida para o desenvolvimento Android. Além disso, sua estrutura organizada facilita futuras extensões ou modificações no sistema, tornando ele mais sustentável e escalável a longo prazo.

# Autores

- Kaio Máximo
- Thomaz Otávio