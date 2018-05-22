# Autenticação #

* **Configuração de variáveis de ambiente**

```php
require __DIR__.'/../vendor/autoload.php';

// Insira aqui o seu KAMBA_API_KEY sem a palavra "Token" como no exemplo abaixo
putenv('KAMBA_API_KEY=7p2RbUyWWCq34cLd8QJJFQtt');

// Insira aqui a URI ou URL da API KAMBA Checkout
putenv('KAMBA_API_URI=https://kamba-api-staging.herokuapp.com/v1/');
```
>**Nota:** Se não informado a variável de ambiente *KAMBA_API_URI* será utilizada a `URI` ou `URL` padrão `https://api.usekamba.com/v1/`

# Exemplo de implementação
* **Criando uma transação**

```php
// Instancia a entidade para realizar a transação
$transaction = new Kamba\Transaction\Request\Transaction;

// Criando uma transação
$transactionResponse = $transaction->create([
	"receiver_id" => "0ad91a92-5c75-41f2-918b-6c1ec3f72b7c",
	"amount"      => 3500.00,
	"description" => "Duas pizzas!",
        "intent"      => PAY_MERCHANT
]);

// Origem do pagamento
echo "Origem: {$transactionResponse->from->firstname}\nEmail: 
{$transactionResponse->from->email}\n";

// Destinatário
echo "Destinatário: {$transactionResponse->to->firstname} \nEmail: 
{$transactionResponse->to->email}\n";

// O corpo da requisição
print_r($transactionResponse);
```
>**Response:** Caso precise mais detalhes sobre a implementação da `API Kamba Checkout` acesse a [documentação](https://docs.usekamba.com/) 

# Reportando um Bug

Se você descobrir qualquer questão relacionada a segurança, por favor, envie um e-mail para **info@usekamba.com**
