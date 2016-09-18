


![](http://cdn-img.easyicon.net/png/5672/567297.gif)
# THE TICKET MACHINE PROJECT                 
***

Em um mundo agitado, onde as coisas acontecem muito rápido, as pessoas não tem tempo para gastar em filas, pagando, tirando dúvidas entre outros. Ticket Machine é um software desenvolvido em java, capaz de incrementar a eficiência e velocidade na compra de bilhetes de trem, ao mesmo tempo, o Ticket Machine garante a segurança e correta contagem de troco sem perder eficácia ou velocidade, para preservar a integridade dos valores solicitados pelo usuário.

<ol>
<li>Como o Ticket Machine funciona?</li>
<li>Catálogo de atores</li>
<li>Diagrama de casos de uso</a></li>
<li>Especificações de caso de uso</li>
<li>Protótipo</a></li>
<li>Diagramas de Classes</li>
<li>Diagramas de Sequência</li>
</ol>




<h3>1 - Para que o Ticket Machine serve?</h3>

A estação de trem disponibiliza a máquina para seus clientes, quando um cliente insere a quantia correta para pagar a passagem do bilhete, a máquina imprime o mesmo, no momento em que os usuários estão efetuando suas compras, a Ticket Machine mantém uma soma da quantidade total de dinheiro coletada, deste modo há uma maior eficiência na hora de devolver o Troco para o respectivo usuário.   

***

<h3>2 - Catálogo de atores</h3>

O ator envolvido é o Cliente que é o usuário da Ticket Machine.

***

<h3>3 - Diagrama de casos de uso</h3>

O cliente pode realizar as operações de Inserir dinheiro, solicitar bilhete, e solicitar troco:


***

<h3>4 - Especificações de caso de uso</h3>

Inserir dinheiro

Identificador	CSU01

Nome	Inserir dinheiro

Atores	Cliente

Sumário: Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.

Complexidade	Médio

Regras de Negócio	N/D
Pré-condições	N/D
Pós-condição	O valor inserido é adicionado ao saldo total disponível.
Pontos de Inclusão	N/D
Pontos de Extensão	N/D

Fluxo Principal
Ações do Ator	Ações do Sistema
        <ol>
        <li>O Cliente insere uma nota de papel-moeda.</li>
	<li>O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.
	<li>O Sistema valida a nota de papel-moeda inserida.
	<li>O Sistema adiciona o valor ao saldo disponível.
	<li>O Sistema informa que a nota de papel-moeda foi aceita.
        <li>O sistema informa o saldo atual. Caso de Uso é encerrado.
        </ol>
Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.

	1. O Sistema devolve a nota de papel-moeda.
	2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.
    3. O Cliente retira a nota de papel-moeda.	
	4. Volta ao passo 6 do Fluxo Principal.


***

<h3>5 - Protótipo</h3>

***

<h3>6 - Diagramas de Classes</h3>

***

<h3>7 - Diagramas de Sequência</h3>

***


     
