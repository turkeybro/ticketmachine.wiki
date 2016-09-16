# TICKET MACHINE - INSPEÇÃO
<i>PROF. CALEBE DE PAULA BIANCHINI</i>

## 1.	Engenharia de Requisitos

As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda sua operação.

### 1.1.	Catálogo dos Atores

<table>
<tr>
<th><b>Ator</b></th>
<th><b>Descrição</b></th>
</tr>
<tr>
<td>Cliente</td>	
<td>Usuário da máquina de vender bilhetes.</td>
</tr>
</table>

###1.2.	Diagrama dos Casos de Uso

![Diagrama Casos de Uso](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem01.png?raw=true)

###1.3.	Especificação dos Casos de Uso

####1.3.1.	CSU01 – Inserir dinheiro

<table>
<tr><td><b>Identificador</b></td>	<td>CSU01</td></tr>
<tr><td><b>Nome</b></td>	<td>Inserir dinheiro</td></tr>
<tr><td><b>Atores</b></td>	<td>Cliente</td></tr>
<tr><td><b>Sumário</b></td>	<td>Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda.</td></tr>
<tr><td><b>Complexidade</b></td>	<td>Médio</td></tr>
<tr><td><b>Regras de Negócio</b></td>	<td>N/D</td></tr>
<tr><td><b>Pré-condições</b></td>	<td>N/D</td></tr>
<tr><td><b>Pós-condição</b></td>	<td>O valor inserido é adicionado ao saldo total disponível.</td></tr>
<tr><td><b>Pontos de Inclusão</b></td>	<td>N/D</td></tr>
<tr><td><b>Pontos de Extensão</b></td>	<td>N/D</td></tr>
</table>

<table>
<tr>
<b>Fluxo Principal</b>
</tr>
<tr>
<td><b>Ações Do Ator</b></td>
<td><b>Ações Do Sistema</b></td>
</tr>
<tr>
<td>1. O Cliente insere uma nota de papel-moeda.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</td>
</tr>
<tr>
<td></td>
<td>3. O Sistema valida a nota de papel-moeda inserida.</td>
</tr>
<tr>
<td></td>
<td>4. O Sistema adiciona o valor ao saldo disponível.</td>
</tr>
<tr>
<td></td>
<td>5. O Sistema informa que a nota de papel-moeda foi aceita.</td>
</tr>
<tr>
<td></td>
<td>6. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<table>
<tr>
<td><b>Fluxo de Exceção 1: 3a. O Sistema não valida a nota de papel-moeda.</b></td>
</tr>
<tr>
<td><b>Ações do Ator</b></td>
<td><b>Ações do Sistema</b></td>
</tr>
<tr>
<td></td>
<td>1. O Sistema devolve a nota de papel-moeda.</td>
</tr>
<tr>
<td></td>
<td>2. Enquanto o Cliente não retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda é inválida.</td>
</tr>
<tr>
<td>3. O Cliente retira a nota de papel-moeda.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>4. Volta ao passo 6 do Fluxo Principal.</td>
</tr>
</table>

####1.3.2	CSU02 – Solicitar bilhete

<table>
<tr>
<td><b>Identificador</b></td>
<td>CSU02</td>
</tr>
<tr>
<td><b>Nome</b></td>
<td>Solicitar Bilhete</td>
</tr>
<tr>
<td><b>Atores</b></td>
<td>Cliente</td>
</tr>
<tr>
<td><b>Sumário</b></td>
<td>Um único bilhete de transporte é impresso.</td>
</tr>
<tr>
<td><b>Complexidade</b></td>
<td>Fácil</td>
</tr>
<tr>
<td><b>Regras de Negócio</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pré-Condições</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pós-Condições</b></td>
<td>Um bilhete é impresso e seu valor é debitado do saldo disponível.</td>
</tr>
<tr>
<td><b>Pontos de Inclusão</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Extensão</b></td>
<td>N/D</td>
</tr>
</table>

<table>
<tr>
<td><b>Fluxo Principal</b></td>
</tr>
<tr>
<td><b>Ações do Ator</b></td>
<td><b>Ações do Sistema</b></td>
</tr>
<tr>
<td>1. O Cliente solicita impressão do bilhete de transporte.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema verifica o saldo e emite o bilhete.</td>
</tr>
<tr>
<td></td>
<td>3. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

<table>
<tr>
<td><b>Fluxo de Exceção 1: 2a. O saldo é insuficiente para emissão do bilhete.</b></td>
</tr>
<tr>
<td><b>Ações do Ator</b></td>
<td><b>Ações do Sistema</b></td>
</tr>
<tr>
<td></td>
<td>1. O Sistema informa que o saldo é insuficiente.</td>
</tr>
<tr>
<td></td>
<td>2. Volta ao passo 3 do Fluxo Principal.</td>
</tr>
</table>

####1.3.2	CSU03 – Solicitar troco

<table>
<tr>
<td><b>Identificador</b></td>
<td>CSU03</td>
</tr>
<tr>
<td><b>Nome</b></td>
<td>Solicitar Troco</td>
</tr>
<tr>
<td><b>Atores</b></td>
<td>Cliente</td>
</tr>
<tr>
<td><b>Sumário</b></td>
<td>O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda</td>
</tr>
<tr>
<td><b>Complexidade</b></td>
<td>Fácil</td>
</tr>
<tr>
<td><b>Regras de Negócio</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pré-Condições</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pós-Condição</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Inclusão</b></td>
<td>N/D</td>
</tr>
<tr>
<td><b>Pontos de Extensão</b></td>
<td>N/D</td>
</tr>
</table>

<table>
<tr>
<td><b>Fluxo Principal</b></td>
</tr>
<tr>
<td><b>Ações do Ator</b></td>
<td><b>Ações do Sistema</b></td>
</tr>
<tr>
<td>1. O Cliente solicita devolução do saldo restante como troco.</td>
<td></td>
</tr>
<tr>
<td></td>
<td>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</td>
</tr>
<tr>
<td></td>
<td>3. O Sistema zera o valor do saldo.</td>
</tr>
<tr>
<td></td>
<td>4. O sistema informa o saldo atual. Caso de Uso é encerrado.</td>
</tr>
</table>

###1.4.	Protótipos

####1.4.1.	Tela principal

![Tela Principal](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem02.png?raw=true)
 
##2.	Projeto Orientado a Objetos

###2.1.	Diagrama de Classes Principal

![Classe Principal](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem03.png?raw=true)

###2.2.	Diagrama de Classes de interação

![Classe de Interação](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem04.png?raw=true)
 
###2.3.	Diagrama de Seqüência – Inserir dinheiro

![Inserir Dinheiro](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem05.png?raw=true)

###2.4.	Diagrama de Seqüência – Solicitar bilhete

![Solicitar Bilhete](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem06.png?raw=true)

###2.5.	Diagrama de Seqüência – Solicitar troco

![Solicitar Troco](https://github.com/turkeybro/ticketmachine/blob/master/Imagens/imagem07.png?raw=true)

É importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.


## 3.	Inspeção

Crie um relatório com o resultado da inspeção deste documento. Liste os defeitos e apresente onde foram encontrados. Classifique os defeitos por categoria (veja tabela abaixo) e quanto à severidade (baixa/média/alta).


<table>
<tr><b>Tabela 1. Defeitos de requisitos [Shull 1998].</b></tr>
<tr>
<td><b>Tipos de Defeito</b></td>
<td><b>Descrição</b></td>
</tr>
<tr>
<td>Omissão</td>
<td>Deve-se à omissão ou negligência de alguma informação necessária ao desenvolvimento do software.</td>
</tr>
<tr>
<td>Ambiguidade</td>
<td>Ocorre quando uma determinada informação não é bem definida, permitindo assim uma interpretação subjetiva, que pode levar a múltiplas interpretações.</td>
</tr>
<tr>
<td>Fato Incorreto</td>
<td>Informações dos artefatos do sistema que são contraditórias com o conhecimento que se tem do domínio da aplicação. </td>
</tr>
<tr>
<td>Inconsistência</td>
<td>Ocorre quando duas ou mais informações são contraditórias entre si.</td>
</tr>
<tr>
<td>Informação Estranha</td>
<td>Informação desnecessária incluída nos requisitos do software que esta sendo desenvolvido</td>
</tr>
</table>

<table>
<tr>
<b>Tabela 2. Defeitos de código [Jones 2009].</b>
</tr>
<tr>
<td><b>Tipos de Defeito</b></td>
<td><b>Descrição</b></td>
</tr>
<tr>
<td>Comissão</td>
<td>Ocorre quando existe algum segmento de código que foi implementado incorretamente, i.e., cuja implementação é diferente do que foi especificado. </td>
</tr>
<tr>
<td>Inicialização</td>
<td>Ocorre quando se tenta acessar uma variável que não foi inicializada. </td>
</tr>
<tr>
<td>Computação</td>
<td>Similar ao defeito de comissão; ocorre quando um valor é definido erroneamente para uma variável.</td>
</tr>
<tr>
<td>Desempenho</td>
<td>Algumas rotinas executam comandos ou laços (loops) desnecessários.</td>
</tr>
<tr>
<td>Controle</td>
<td>Ocorre quando um comando de desvio condicional é usado de forma incorreta.</td>
</tr>
<tr>
<td>Excesso</td>
<td>Existem trechos de código irrelevantes e desnecessários.</td>
</tr>
<tr>
<td>Dados</td>
<td>Ocorre quando uma estrutura de dados é manipulada de forma incorreta (por exemplo, quando se tenta acessar um índice inexistente de um vetor/matriz).</td>
</tr>
</table>

## 4.	Referências

Pötter, H.; Schots, M. , 2011. <i>InspectorX: Um Jogo para o Aprendizado em Inspeção de Software.</i> Anais do FEES11 - Fórum de Educação em Engenharia de Software, São Paulo-SP, Brasil.

Jones, C., 2009. <i>Software Engineering Best Practices</i>, McGraw-Hill Inc., New York, USA.

Shull, F., 1998. <i>Developing Techniques for Using Software Documents: A Series of Empirical Studies</i>, Ph.D. Thesis, University of Maryland, College Park.



