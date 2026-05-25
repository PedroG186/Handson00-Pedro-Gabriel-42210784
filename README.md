import java.util.ArrayList;

public class handson00 {
    public static void main(String[] args) {
        
        ArrayList<String> compras = new ArrayList<>();

        compras.add("Ovos");
        compras.add("Feijao");
        compras.add("Leite");
        compras.add("Açucar");
        compras.add("Café");

        System.out.println(" Produtos na Lista:");
        for (String produto : compras) {
            System.out.println("- " + produto);
        }

        System.out.println("\nQuantidade total de produtos: " + compras.size());
    }
}

-----------------------------------------------------------------------------------------------------
import java.util.ArrayList;

public class handson00 {
    public static void main(String[] args) {
        
        ArrayList<Double> notas = new ArrayList<>();

        notas.add(8.0);
        notas.add(7.5);
        notas.add(5.5);
        notas.add(9.5);

        double soma = 0.0;
        for (double nota : notas) {
            soma += nota;
        }
        double media = soma / notas.size();

        System.out.printf("A média da turma é: %.2f\n", media);

        if (media >= 7.0) {
            System.out.println(" A turma ficou com média maior ou igual a 7.");
        } else {
            System.out.println(" A turma ficou com média abaixo de 7.");
        }
    }
}

-----------------------------------------------------------------------------------------------------------
import java.util.HashSet;
import java.util.Set;

public class handson00 {
    public static void main(String[] args) {
        
        Set<String> alunosPresentes = new HashSet<>();

        
        alunosPresentes.add("Gleissiane");
        alunosPresentes.add("Pedro");
        alunosPresentes.add("Carlos");
        alunosPresentes.add("Ana"); 
        alunosPresentes.add("Pedro");
        alunosPresentes.add("Gleissiane"); 

        System.out.println(" Alunos Presentes ");
        for (String aluno : alunosPresentes) {
            System.out.println(aluno);
        }

        System.out.println("\nQuantidade de alunos presentes: " + alunosPresentes.size());
    }
}
-------------------------------------------------------------------------------------------------------
public class handson00 {
    public static void main(String[] args) {
        
        HashSet<String> alunosPresentes = new HashSet<>();

        
        alunosPresentes.add("Gleissiane");
        alunosPresentes.add("Pedro");
        alunosPresentes.add("Carlos");
        alunosPresentes.add("Ana"); 
        alunosPresentes.add("Pedro");
        alunosPresentes.add("Gleissiane"); 

        System.out.println(" Alunos Presentes ");
        for (String aluno : alunosPresentes) {
            System.out.println(aluno);
        }

        System.out.println("\nQuantidade de alunos presentes: " + alunosPresentes.size());
    }
}
-------------------------------------------------------------------------------------------------
import java.util.HashMap;
import java.util.Scanner;

public class handson00 {
    public static void main(String[] args) {
        
        HashMap<Integer, String> mapaAlunos = new HashMap<>();
        Scanner scanner = new Scanner(System.in);
        int opcao;

        do {
            System.out.println("\nMENU DE GERENCIAMENTO");
            System.out.println("1. Cadastrar Aluno");
            System.out.println("2. Buscar Aluno por Matrícula");
            System.out.println("3. Remover Aluno por Matrícula");
            System.out.println("4. Mostrar Todos os Alunos");
            System.out.println("5. Sair");
            System.out.print("Escolha uma opção: ");
            opcao = scanner.nextInt();
            scanner.nextLine(); 

            switch (opcao) {
                case 1:
                    System.out.print("Digite o número da matrícula: ");
                    int matriculaCadastrar = scanner.nextInt();
                    scanner.nextLine(); 
                    System.out.print("Digite o nome do aluno: ");
                    String nomeCadastrar = scanner.nextLine();
                    
                    
                    mapaAlunos.put(matriculaCadastrar, nomeCadastrar);
                    System.out.println("Aluno cadastrado com sucesso!");
                    break;

                case 2:
                    System.out.print("Digite a matrícula para buscar: ");
                    int matriculaBuscar = scanner.nextInt();
                    
                    
                    if (mapaAlunos.containsKey(matriculaBuscar)) {
                        String alunoEncontrado = mapaAlunos.get(matriculaBuscar);
                        System.out.println("Aluno encontrado: " + alunoEncontrado);
                    } else {
                        System.out.println("Matrícula não encontrada.");
                    }
                    break;

                case 3:
                    System.out.print("Digite a matrícula para remover: ");
                    int matriculaRemover = scanner.nextInt();
                    
                    
                    String alunoRemovido = mapaAlunos.remove(matriculaRemover);
                    if (alunoRemovido != null) {
                        System.out.println("Aluno '" + alunoRemovido + "' removido com sucesso!");
                    } else {
                        System.out.println("Matrícula não encontrada para remoção.");
                    }
                    break;

                case 4:
                    System.out.println("\n LISTA DE ALUNOS CADASTRADOS ");
                    if (mapaAlunos.isEmpty()) {
                        System.out.println("Nenhum aluno cadastrado no momento.");
                    } else {
                        
                        for (Integer mat : mapaAlunos.keySet()) {
                            System.out.println("Matrícula: " + mat + " | Nome: " + mapaAlunos.get(mat));
                        }
                    }
                    break;

                case 5:
                    System.out.println("Encerrando o programa");
                    break;

                default:
                    System.out.println("Opção inválida! Tente novamente.");
            }
        } while (opcao != 5);

    }
}
------------------------------------------------------------------------------------------------------------------
import java.util.LinkedList;
import java.util.Queue;

public class handson00 {
    public static void main(String[] args) {

        Queue<String> filaClientes = new LinkedList<>();

        filaClientes.add("Maria");
        filaClientes.add("Pedro");
        filaClientes.add("joao");
        filaClientes.add("Gleissiane");
        filaClientes.add("Eduardo");

        System.out.println(" Fila Inicial ");
        System.out.println(filaClientes);

        System.out.println("\nPróximo a ser atendido: " + filaClientes.peek());

        System.out.println("\nAtendendo: " + filaClientes.poll());
        System.out.println("Atendendo: " + filaClientes.poll());

        System.out.println("\n Fila Atualizada ");
        System.out.println(filaClientes);
    }
}

----------------------------------------------------------------------------------------------------------------------
public class Livro {
    private int codigo;
    private String titulo;
    private String autor;
    private boolean disponivel;

    public Livro(int codigo, String titulo, String autor) {
        this.codigo = codigo;
        this.titulo = titulo;
        this.autor = autor;
        this.disponivel = true; 
    }

    
    public int getCodigo() {
        return codigo;
    }

    public String getTitulo() {
        return titulo;
    }

    public String getAutor() {
        return autor;
    }

    public boolean isDisponivel() {
        return disponivel;
    }

    public void setDisponivel(boolean disponivel) {
        this.disponivel = disponivel;
    }

    @Override
    public String toString() {
        return "Código: " + codigo + 
               " | Título: '" + titulo + '\'' + 
               " | Autor: '" + autor + '\'' + 
               " | Status: " + (disponivel ? "Disponível" : "Indisponível");
    }
}


-------------------
import java.util.ArrayList;
import java.util.Scanner;

public class SistemaBiblioteca {
    public static void main(String[] args) {
        ArrayList<Livro> biblioteca = new ArrayList<>();
        Scanner scanner = new Scanner(System.in);
        int opcao;

        do {
            System.out.println("\n MENU");
            System.out.println("1 - Cadastrar livro");
            System.out.println("2 - Listar livros");
            System.out.println("3 - Emprestar livro");
            System.out.println("4 - Devolver livro");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opção: ");
            opcao = scanner.nextInt();
            scanner.nextLine(); 

            switch (opcao) {
                case 1:
                    System.out.print("Digite o código do livro: ");
                    int codigo = scanner.nextInt();
                    scanner.nextLine();
                    
                    System.out.print("Digite o título do livro: ");
                    String titulo = scanner.nextLine();
                    
                    System.out.print("Digite o autor do livro: ");
                    String autor = scanner.nextLine();

                    biblioteca.add(new Livro(codigo, titulo, autor));
                    System.out.println("Livro cadastrado com sucesso!");
                    break;

                case 2:
                    if (biblioteca.isEmpty()) {
                        System.out.println("Nenhum livro cadastrado.");
                    } else {
                        System.out.println("\n--- LISTA DE LIVROS ---");
                        for (Livro livro : biblioteca) {
                            System.out.println(livro);
                        }
                    }
                    break;

                case 3:
                    System.out.print("Digite o código do livro para emprestar: ");
                    int codEmprestimo = scanner.nextInt();
                    Livro livroEmprestar = buscarLivro(biblioteca, codEmprestimo);

                    if (livroEmprestar == null) {
                        System.out.println("Livro não encontrado.");
                    } else if (!livroEmprestar.isDisponivel()) {
                        System.out.println("Este livro já está emprestado!");
                    } else {
                        livroEmprestar.setDisponivel(false);
                        System.out.println("Empréstimo realizado com sucesso!");
                    }
                    break;

                case 4:
                    System.out.print("Digite o código do livro para devolver: ");
                    int codDevolucao = scanner.nextInt();
                    Livro livroDevolver = buscarLivro(biblioteca, codDevolucao);

                    if (livroDevolver == null) {
                        System.out.println("Livro não encontrado.");
                    } else if (livroDevolver.isDisponivel()) {
                        System.out.println("Este livro já estava disponível na biblioteca.");
                    } else {
                        livroDevolver.setDisponivel(true);
                        System.out.println("Devolução realizada com sucesso!");
                    }
                    break;

                case 0:
                    System.out.println("Encerrando o sistema...");
                    break;

                default:
                    System.out.println("Opção inválida! Tente novamente.");
            }
        } while (opcao != 0);

        scanner.close();
    }

    // Método auxiliar para buscar um livro pelo código dentro da lista
    private static Livro buscarLivro(ArrayList<Livro> lista, int codigo) {
        for (Livro livro : lista) {
            if (livro.getCodigo() == codigo) {
                return livro;
            }
        }
        return null;
    }
}


--------------------------------------------------------------------------------------------------------------------
import java.util.ArrayList;
import java.util.Scanner;

class Pedido {
    private int numero;
    private String nomeCliente;
    private String itemPedido;
    private double valor;
    private String status;

    public Pedido(int numero, String nomeCliente, String itemPedido, double valor) {
        this.numero = numero;
        this.nomeCliente = nomeCliente;
        this.itemPedido = itemPedido;
        this.valor = valor;
        this.status = "PENDENTE";
    }

    public int getNumero() { return numero; }
    public String getNomeCliente() { return nomeCliente; }
    public String getItemPedido() { return itemPedido; }
    public double getValor() { return valor; }
    public String getStatus() { return status; }

    public void setStatus(String status) { this.status = status; }

    @Override
    public String toString() {
        return "Pedido #" + numero + 
               " | Cliente: " + nomeCliente + 
               " | Item: " + itemPedido + 
               " | Valor: R$ " + String.format("%.2f", valor) + 
               " | Status: " + status;
    }
}

public class SistemaLanchonete {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        ArrayList<Pedido> pedidos = new ArrayList<>();
        int contadorPedidos = 1;

        int opcao;
        do {
            System.out.println("\n MENU LANCHONETE ");
            System.out.println("1 - Cadastrar pedido");
            System.out.println("2 - Listar pedidos");
            System.out.println("3 - Atualizar status de um pedido");
            System.out.println("4 - Buscar pedido pelo número");
            System.out.println("5 - Mostrar valor total dos pedidos");
            System.out.println("0 - Sair");
            System.out.print("Escolha uma opcao: ");
            opcao = scanner.nextInt();
            scanner.nextLine(); 

            switch (opcao) {
                case 1:
                    System.out.print("Nome do cliente: ");
                    String nome = scanner.nextLine();
                    System.out.print("Item pedido: ");
                    String item = scanner.nextLine();
                    System.out.print("Valor (ex: 15.50): ");
                    double valor = scanner.nextDouble();
                    
                    Pedido novoPedido = new Pedido(contadorPedidos, nome, item, valor);
                    pedidos.add(novoPedido);
                    System.out.println("Pedido #" + contadorPedidos + " cadastrado com sucesso!");
                    contadorPedidos++;
                    break;

                case 2:
                    if (pedidos.isEmpty()) {
                        System.out.println("Nenhum pedido registrado.");
                    } else {
                        for (Pedido p : pedidos) {
                            System.out.println(p);
                        }
                    }
                    break;

                case 3:
                    System.out.print("Digite o numero do pedido que deseja atualizar: ");
                    int numAtualizar = scanner.nextInt();
                    Pedido pedidoEncontrado = buscarPedido(pedidos, numAtualizar);

                    if (pedidoEncontrado != null) {
                        System.out.println("Status atual: " + pedidoEncontrado.getStatus());
                        System.out.print("Novo status (1-PENDENTE, 2-PREPARANDO, 3-FINALIZADO): ");
                        int tipoStatus = scanner.nextInt();
                        switch (tipoStatus) {
                            case 1: pedidoEncontrado.setStatus("PENDENTE"); break;
                            case 2: pedidoEncontrado.setStatus("PREPARANDO"); break;
                            case 3: pedidoEncontrado.setStatus("FINALIZADO"); break;
                            default: System.out.println("Opcao invalida. Status nao alterado.");
                        }
                        System.out.println("Status atualizado com sucesso!");
                    } else {
                        System.out.println("Pedido nao encontrado.");
                    }
                    break;

                case 4:
                    System.out.print("Digite o numero do pedido: ");
                    int numBuscar = scanner.nextInt();
                    Pedido pBuscado = buscarPedido(pedidos, numBuscar);
                    if (pBuscado != null) {
                        System.out.println(pBuscado);
                    } else {
                        System.out.println("Pedido nao encontrado.");
                    }
                    break;

                case 5:
                    double total = 0;
                    for (Pedido p : pedidos) {
                        total += p.getValor();
                    }
                    System.out.println("Valor total de todos os pedidos: R$ " + String.format("%.2f", total));
                    break;

                case 0:
                    System.out.println("Encerrando o sistema...");
                    break;

                default:
                    System.out.println("Opcao invalida!");
            }
        } while (opcao != 0);

        scanner.close();
    }

    private static Pedido buscarPedido(ArrayList<Pedido> pedidos, int numero) {
        for (Pedido p : pedidos) {
            if (p.getNumero() == numero) {
                return p;
            }
        }
        return null;
    }
}





