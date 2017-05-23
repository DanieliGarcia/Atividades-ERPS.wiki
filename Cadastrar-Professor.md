### NOME
Cadastrar Professor

### DESCRIÇÃO
Efetuar o cadastro de professor no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Cadastro de curso
2. Cadastro de disciplina

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de professor
2. Sistema exibe listagem com os professores já cadastradas
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de turmas, com os seguintes campos: CODIGO_PROFESSOR, NOME, CPF TURNO, CURSO, ANO, DISCIPLINA
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1, RN2
7. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

### FLUXOS ALTERNATIVOS
**Nome da Turma Duplicado**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem " Já existe turma com o mesmo nome"

### ESTRUTURA DE DADOS
**TURMA**
1. NOME
2. DISCIPLINA
3. TURNO
4. CURSO
5. ANO LETIVO


### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da turma
 - O sistema não deve permitir o cadastro de turma com um nome já existente.

**(RN2)** Validar a duplicidade de curso/ano/disciplina
 - O sistema deve permitir o cadastro de turma por ano para disciplina e curso. 