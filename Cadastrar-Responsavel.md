### NOME
Cadastrar Responsavel

### DESCRIÇÃO
Efetuar o cadastro de Responsavel pelo Aluno no sistema

### ATORES
1. Secretária

### PRÉ-CONDIÇÕES
1. Cadastro de aluno
2. Cadastro de curso

### FLUXO PRINCIPAL
1. Usuário acessa o cadastro de Responsavel
2. Sistema exibe a listagem dos Responsaveis já cadastrados
3. Usuário seleciona opção "INCLUIR"
4. Usuário digita o CPF do aluno, sistema valida a regra RN1, se já for cadastrado o sistema pede para confirmar os dados. 
5. Usuário escolhe a opção de SALVAR caso não tenha alterações ou de ALTERAR se houver. 
6. Sistema exibe a tela de cadastro de professor, com os seguintes campos: NOME, DATA_NASCIMENTO, DOCUMENTO_IDENTIFICACAO, NOME_MAE, NOME_PAI, ENDERECO, BAIRRO, CIDADE,TELEFONE_RESIDENCIAL,TELEFONE_CELULAR.
7. Usuário preenche todos os campos e clica em "SALVAR"
8. Sistema valida as informações de acordo com a regra: RN2
9. O sistema solicitará o cadastro do responsavel pelo aluno. 
10. Sistema exibe mensagem de sucesso "Turma salva com sucesso"

### FLUXOS ALTERNATIVOS
**CPF do Responsavel**
1. Sistema valida regra de negócio RN1
2. Sistema exibe mensagem " Já existe rsponsavel cadastrado com o CPF informado, atualize o cadastro ou informe outro CPF válido"

**CPF do Aluno duplicado**
1. Sistema valida regra de negócio RN2
2. Sistema exibe mensagem " Já existe aluno vinculado a outro CPF, atualize o cadastro ou informe outro CPF válido"


### ESTRUTURA DE DADOS
**ALUNO**
1. NOME
2. DATA DE NASCIMENTO
3. DOCUMENTO DE IDENTIFICACAO
4. NOME PAI
5. NOME MAE
6. RUA
7. NUMERO DA RESIDENCIA
8. COMPLEMENTO
9. BAIRRO
10. CIDADE
11. TELEFONE RESIDENCIAL
12. TELEFONE CELULAR

### REGRAS DE NEGÓCIO
**(RN1)** Validar o CPF do responsavel
 - O sistema não deve permitir o cadastro de um responsavel com um CPF já existente.

**(RN2)** Validar o CPF do aluno
 - O sistema não deve permitir o cadastro de um aluno com um CPF já existente.