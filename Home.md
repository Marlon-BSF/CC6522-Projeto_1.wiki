# DIAGRAMA DE CASOS DE USO

![diagramaCasosDeUso](https://github.com/Marlon-BSF/CC6522-Projeto_1/assets/143034525/56328107-71d9-4586-baf9-ea7e439732da)

## UC1-Cadastrar

### Fluxo Principal

1. Aluno informa os dados ao bibliotecário
2. Bibliotecário registra os dados do aluno no sistema
3. Aluno escolhe uma senha
4. Bibliotecário registra uma foto do aluno
5. Sistema conclui o cadastro

### Fluxos Alternativos

4.1. Aluno cadastra biometria
5. Sistema conclui o cadastro

## UC2-Renovar Empréstimo

### Fluxo Principal

1. Aluno solicita a renovação do empréstimo
2. Bibliotecário solicita o RA do aluno
3. Bibliotecário consulta no sistema o livro a ser renovado
4. Sistema renova o empréstimo do aluno

### Fluxo Alternativo

1. Aluno acessa o site da biblioteca
2. Sistema mostra a página inicial
3. Aluno consulta os dados do empréstimo
4. Aluno solicita renovação

## UC3-Alugar Livro

### Fluxo Principal

1. Aluno solicita ao bibliotecário para alugar um livro
2. O bibliotecário verifica a disponibilidade do livro
3. Se o livro estiver disponível, o bibliotecário registra o empréstimo para o aluno
4. O bibliotecário entrega o livro para o aluno
5. O aluno recebe o livro e o empréstimo é registrado em seu RA

### Fluxo Alternativo

1. Aluno solicita ao bibliotecário o livro reservado
2. Bibliotecário consulta o sistema para confirmar a reserva do livro
3. caso a reserva for confirmada, bibliotecário entrega o livro ao aluno
4. Bibliotecário registra o empréstimo no RA do aluno

## UC4-Devolver livro

### Fluxo Principal

1. Aluno leva o livro ao bibliotecário
2. Bibliotecário registra a devolução no sistema
3. Bibliotecário confirma a devolução ao aluno

## UC5-Pagar multa

### Fluxo Principal

1. O aluno solicita ao bibliotecário sua multa pendente
2. Bibliotecário verifica no sistema a multa associada ao aluno
3. Bibliotecário informa ao aluno o valor da multa e gera um boleto
4. Aluno acessa sua conta bancaria e realiza o pagamento
5. O banco processa o pagamento e envia uma confirmação para o sistema da biblioteca
6. Bibliotecário registra o pagamento da multa no sistema

### Fluxo Alternativo

1. Aluno escolhe PIX como método de pagamento
2. Sistema gera um QRcode 
3. Aluno escaneia o QRcode e realiza o pagamento pelo aplicativo do banco
4. Banco processa o pagamento e envia uma confirmação ao sistema da biblioteca
5. Bibliotecário registra o pagamento da multa

## UC6-Consultar dados do emprestimo

### Fluxo Principal

1. Aluno acessa o site da biblioteca
2. Sistema mostra a pagina inicial
3. aluno seleciona a opção de consulta de empréstimo
4. aluno insere os dados necessários para a consulta
5. Sistema verifica se há empréstimos com os dados inseridos
6. Se houver, sistema mostra as informações de empréstimo

### Fluxo alternativo

1. Aluno solicita para o bibliotecário consultar os seus dados de empréstimo
2. Bibliotecário acessa o sistema e insere os dados de empréstimo
3. Sistema mostra as informações de empréstimo

## UC7-Consultar livro

### Fluxo Principal

1. Aluno acessa o site da biblioteca
2. Sistema mostra a pagina inicial
3. Aluno digita na barra de pesquisa o nome do livro desejado
4. Sistema mostra os livros disponíveis com esse nome

### Fluxo Alternativo

1. Aluno questiona da disponibilidade de um livro para o bibliotecário
2. Bibliotecário acesa o sistema e procura o nome do livro desejado pelo aluno
3. Sistema mostra os livros disponíveis com o nome pesquisado

## UC8-Registrar Livro

### Fluxo Principal

1. Bibliotecario recebe livros novos
2. Biblitecario acessa o sistema e seleciona a opção de cadastrar livro
3. Sistema pede informações dos livros novos
4. Bibliotecario preenche as informações e atualiza o sistema

## UC9-Reservar Livro

### Fluxo Principal

1. Aluno acessa o site da biblioteca e pesquisa o livro desejado
2. Sistema mostra as opções de livro
3. Aluno seleciona a opção de reservar o livro
4. Sistema pede o RA do aluno
5. Aluno preenche o RA solicitado pelo sistema
6. Sistema registra a reserva efetuada pelo aluno

### Fluxo Alternativo

1. Aluno solicita ao bibliotecário para que ele efetue a reserva de um livro
2. Bibliotecário acessa o sistema e pesquisa as informações do livro desejado
3. Bibliotecário pede a confirmação de dados do aluno
4. Sistema registra a reserva











