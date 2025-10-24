#include <iostream>
#include <string>
#include <iomanip> // para formatar valores monetários
using namespace std;

// Classe Cliente: representa um cliente do banco
class Cliente {
private:
    string nome;
    string cpf;

public:
    // Construtor
    Cliente(string nome, string cpf) {
        this->nome = nome;
        this->cpf = cpf;
    }

    // Métodos getter
    string getNome() const { return nome; }
    string getCPF() const { return cpf; }
};

// Classe ContaBancaria: representa uma conta e suas operações
class ContaBancaria {
private:
    int numero;
    double saldo;
    Cliente titular;

public:
    // Construtor (saldo padrão = 0)
    ContaBancaria(int numero, Cliente titular, double saldo = 0.0)
        : numero(numero), titular(titular), saldo(saldo) {}

    // Depositar um valor
    void depositar(double valor) {
        if (valor > 0) {
            saldo += valor;
            cout << fixed << setprecision(2);
            cout << "Depósito de R$ " << valor << " realizado na conta " << numero << "." << endl;
        } else {
            cout << "Valor de depósito inválido." << endl;
        }
    }

    // Sacar um valor (verifica saldo)
    void sacar(double valor) {
        if (valor > saldo) {
            cout << "Saldo insuficiente para saque na conta " << numero << "." << endl;
        } else if (valor <= 0) {
            cout << "Valor inválido para saque." << endl;
        } else {
            saldo -= valor;
            cout << fixed << setprecision(2);
            cout << "Saque de R$ " << valor << " realizado na conta " << numero << "." << endl;
        }
    }

    // Transferir para uma conta
    void transferir(double valor, ContaBancaria &destino) {
        if (valor > saldo) {
            cout << "Saldo insuficiente para transferir da conta " << numero << "." << endl;
        } else if (valor <= 0) {
            cout << "Valor inválido para transferência." << endl;
        } else {
            saldo -= valor;
            destino.depositar(valor);
            cout << fixed << setprecision(2);
            cout << "Transferido: R$ " << valor
                 << " da conta " << numero
                 << " para a conta " << destino.numero << "." << endl;
        }
    }

    // Transferir para duas contas (valor dividido igualmente)
    void transferir(double valor, ContaBancaria &destino1, ContaBancaria &destino2) {
        double metade = valor / 2.0;
        if (valor > saldo) {
            cout << "Saldo insuficiente para transferir da conta " << numero << "." << endl;
        } else if (valor <= 0) {
            cout << "Valor inválido para transferência." << endl;
        } else {
            saldo -= valor;
            destino1.depositar(metade);
            destino2.depositar(metade);

            cout << fixed << setprecision(2);
            cout << "Transferido: R$ " << metade
                 << " para cada conta (" << destino1.numero
                 << " e " << destino2.numero
                 << ") da conta " << numero << "." << endl;
        }
    }

    // Exibir saldo
    void exibirSaldo() const {
        cout << fixed << setprecision(2);
        cout << "Saldo atual da conta " << numero << ": R$ " << saldo << endl;
    }

    // Exibir informações da conta
    void exibirInformacoes() const {
        cout << "Titular: " << titular.getNome()
             << ", CPF: " << titular.getCPF() << endl;
        cout << fixed << setprecision(2);
        cout << "Número da Conta: " << numero
             << ", Saldo: R$ " << saldo << endl << endl;
    }
};

int main() {
    // Criação dos clientes
    Cliente cliente1("Ana", "111.111.111-11");
    Cliente cliente2("Bruno", "222.222.222-22");
    Cliente cliente3("Carla", "333.333.333-33");

    // Criação das contas bancárias
    ContaBancaria conta1(1001, cliente1, 1000.0);
    ContaBancaria conta2(1002, cliente2);
    ContaBancaria conta3(1003, cliente3);

    // Operações
    conta1.exibirSaldo();
    cout << endl;

    conta1.transferir(200.0, conta2);
    conta1.transferir(300.0, conta2, conta3);
    cout << endl;

    // Exibe resultados finais
    conta1.exibirInformacoes();
    conta2.exibirInformacoes();
    conta3.exibirInformacoes();

    return 0;
}








