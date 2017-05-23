### NOME
Cadastrar Disciplina

### DESCRIÇÃO
Efetuar o cadastro de disciplinas no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Cadastro de curso

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de disciplina
2. Sistema exibe as disciplinas já cadastradas
3. Usuário seleciona opção "INCLUIR"
4. Sistema exibe a tela de cadastro de disciplinas, com os seguintes campos: CODIGO_DISCIPLINA, DESCRICAO, VIGENCIA, AREA, CURSO.
5. Usuário preenche todos os campos e clica em "SALVAR"
6. Sistema valida as informações de acordo com as regras: RN1
7. Sistema exibe mensagem de sucesso "Disciplina salva com sucesso"

### FLUXOS ALTERNATIVOS
**Descrição da Disciplina Duplicado**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem " Já existe disciplina com o mesmo nome"


### ESTRUTURA DE DADOS
**TURMA**
1. CODIGO_DISCIPLINA
2. DESCRICAO
3. VIGENCIA
4. AREA
5. CURSO


### REGRAS DE NEGÓCIO
**(RN1)** Validar o nome da turma
 - O sistema não deve permitir o cadastro de disciplina com um nome já existente.
