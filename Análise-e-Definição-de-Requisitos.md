### Requisitos Funcionais

## Cadastro de Usuários

    Os usuários devem poder criar contas no aplicativo.
    Os usuários devem poder logar e deslogar do aplicativo.

## Interação entre usuários
    
    Os usuários devem poder fazer transações bancárias entre sí de forma automática.

## Previsão de juros na poupança
    
    Os usuários devem poder ter uma previsão de quantos vão ter no próximo mês de juro composto na seção de poupança.

## Pagamento de contas

    Os usuários devem poder pagar contas utilizando o aplicativo.


## Requisitos de Segurança
   
    Deverá haver autenticação para qualquer manipulação monetária que o usuário tentar fazer.
    Os dados do usuário deverão ser escondidos através de criptografias.


### Modelo de Diagrama de Classes para Sistema MyBank App

## class Cliente:
    """
    Classe que representa um cliente.

    Propriedades:
        Id (GUID): Id associado ao cliente.
        Chave PIX (string): Chave para transferência entre contas.
        Nome (string): Nome do cliente.
        Email (string): Endereço de e-mail associado à conta.
        Dinheiro (float): Dinheiro geral do usuário.
        Poupança (Poupanca): Dinheiro salvo na poupança do usuário.
        Cartão (Cartao): Cartão do usuário.

    Métodos:
        Transferir(float dinheiro, string chavePix): permite fazer uma transferência para outro cliente.
    """

## class Poupanca:
    """
    Classe que representa a poupança de um cliente.

    Propriedades:
        saldo (float): Saldo atual na poupança.

    Métodos:
        AdicionarValor(float valor): Permite que o usuário incremente ainda mais o valor da poupança.
        RemoverValor(float valor): Permite que o usuário saque parte do dinheiro da poupança e transfira pra conta-corrente.
    """

## class Cartao:
    """
    Classe que representa o cartão de crédito de um cliente.

    Propriedades:
        credito_disponivel (float): Crédito disponível para uso.
        faturas (List[Fatura]): Lista de faturas do cartão.

    Métodos:
        PagarFatura(): Permite que o usuário pague a fatura que está em aberto.
    """

## class Fatura:
    """
    Classe que representa uma fatura do cartão de crédito.

    Propriedades:
        valor_total_compra (float): Valor da compra associada à fatura.
        pago (bool): Indica se a fatura foi paga.
        conta (list<Conta>): lista de contas associada a fatura.
 
    Métodos:
        PagarFatura(): Paga a fatura como um todo se tiver algum item que ainda não foi pago.
    """

## class Conta:
    """
    Classe que representa uma conta da fatura do cartão de crédito.

    Propriedades:
        valor_compra (float): Valor da compra associada à conta.
        descricao_compra (string): Descrição da compra associada à conta.
        pago (bool): Indica se a conta foi paga.
        
    Métodos:
        PagarConta(): Paga a conta se estiver em aberto.
    """
    