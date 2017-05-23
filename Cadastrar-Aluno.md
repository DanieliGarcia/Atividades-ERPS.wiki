### NOME
Cadastrar Aluno

### DESCRIÇÃO
Efetuar o cadastro de alunos no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Cadastro de curso
2. Cadastro de disciplina
3. Cadastro de turmas

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de alunos
2. Sistema exibe a listagem dos alunos já cadastrados
3. Usuário seleciona opção "INCLUIR"
4. Usuário digita o CPF do aluno, sistema valida a regra RN1, se já for cadastrado o sistema pede para confirmar os dados. 
5. Usuário escolhe a opção de SALVAR caso não tenha alterações ou de ALTERAR se houver. 
6. Sistema exibe a tela de cadastro de aluno, com os seguintes campos: NOME, DATA_NASCIMENTO, DOCUMENTO_IDENTIFICACAO, NOME_MAE, NOME_PAI, ENDERECO, BAIRRO, CIDADE, TELEFONE_RESIDENCIAL, TELEFONE_CELULAR.   
7. Usuário preenche todos os campos e clica em "SALVAR"
8. Sistema valida as informações de acordo com a regra: RN2
9. O sistema solicitará o cadastro do responsavel pelo aluno. 
10. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

### FLUXOS ALTERNATIVOS
**CPF do Aluno duplicado**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem " Já existe aluno cadastrado com o CPF informado, atualize o cadastro ou informe outro CPF válido"


### ESTRUTURA DE DADOS
**ALUNO**
01. NOME
02. DATA DE NASCIMENTO
03. DOCUMENTO DE IDENTIFICACAO
04. NOME PAI
05. NOME MAE
06. RUA
07. NUMERO DA RESIDENCIA
08. COMPLEMENTO
09. BAIRRO
10. CIDADE
11. CEP
12. TELEFONE RESIDENCIAL
13. TELEFONE CELULAR


### REGRAS DE NEGÓCIO
**(RN1)** Validar o CPF do Aluno
 - O sistema não deve permitir o cadastro de um aluno com um CPF já existente.

**(RN2)** Validar a maioridade do usuário
 - O sistema deve verificar se o aluno tem mais que 18 anos caso não seja maior de idade deverá solicitar o cadastro do responsável pelo aluno.

 