### NOME
Consultar notas

### DESCRIÇÃO
Consultar as Notas do Aluno

### ATORES
1. Professor
2. Aluno

### PRÉ-CONDIÇÕES
1. [Cadastrar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Aluno)
2. [Cadastrar Turma](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. [Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)
4. [Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
5. [Cadastrar Professor](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Professor)
6. [Notas Trabalho](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Notas-Trabalhos)
7. [Notas Avaliação](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Nota-Avalia%C3%A7%C3%B5es)

### FLUXO PRINCIPAL
01. O aluno acessa o sistema com seu login e senha
02. Validar RN1 (Valida dados do Aluno)
03. O Usuário seleciona a disciplina que deseja visualizar a nota
04. Validar RN2 (Valida se o aluno esta vinculado a disciplina)
05. O sistema exibe uma tela com as notas separadas por bimestre
06. O sistema exibe em modo consulta as notas de trabalhos e de avaliações
08. Validar RN3 (Valida se existem notas cadastradas para o aluno)
07. O sistema permite que o usuário veja em consulta os detalhes da nota
08. O Usuário seleciona a consulta de qual nota quer detalhada
09. O sistema exibe o detalhamento da nota.
10. O sistema apresenta a descrição e os detalhes do trabalho ou avaliação cadastrados.
11. O sistema apresenta a observação caso tenha sido digitada no momento em que a nota foi digitada.
12. O Usuário pode solicitar a reavaliação do trabalho ou avaliação.
13. O sistema exibe uma tela de confirmação da solicitação e prazo para que a solicitação seja concluída
14. O Usuário pode escolher a opção de confirmar a solicitação ou de cancelar a solicitação. 
15. O sistema fecha a tela de consulta de notas
16. O sistema apresenta a frequência do aluno
17. Valida RN4 (Validar frequência do Aluno)
18. Sistema exibe em tela a frequência
19. O sistema exibe a média do aluno
20. Validar RN5 (Validar média do Aluno)
21. O sistema exibe em tela se o Aluno esta aprovado ou se está em exame
22. O sistema fecha a consulta

### FLUXOS ALTERNATIVOS
**Fluxo Alternativo - Passo 02 (Valida dados do Aluno)**

1. Usuário seleciona o login e senha
2. O sistema valida o cadastro do aluno caso os dados estejam incorretas o sistema exibe uma mensagem " Os dados estão incorretos, verifique o login e senha"
2. O sistema exibe uma mensagem "Ainda não está cadastrado, clique aqui e efetue seu cadastro"
3. O sistema não efetua o login do aluno

**Fluxo Alternativo - Passo 04 (Valida se o aluno esta vinculado a disciplina)**

1. Usuário seleciona o alunos porém ele não está vinculado a disciplina
2. O sistema exibe uma mensagem "O aluno não está vinculado a disciplina selecionada"
3. O sistema não efetua a seleção do aluno

**Fluxo Alternativo - Passo 08 (Valida se existem notas cadastradas para o aluno)**

1. O sistema valida se existem notas cadastradas para o usuário, caso não haja
2. O sistema exibe uma mensagem "Não há notas cadastradas"
3. O sistema não efetua a consulta das notas

**Fluxo Alternativo - Passo 17 (Validar frequência do Aluno)**

1. O sistema valida a frequência do aluno
2. O sistema verifica se a frequência se for <= 75% 
3. O sistema exibe uma mensagem "Aluno reprovado por frequência insuficiente"

**Fluxo Alternativo - Passo 20 (Validar média do Aluno)**

1. O sistema valida a média do aluno
2. Sistema valida se a média das notas for >= 7.0, o aluno esta "Aprovado"
3. Sistema valida se a média das notas for < 7.0, o aluno esta "Em exame"

### ESTRUTURA DE DADOS
**CONSULTAR NOTAS**
1. [TURMA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
2. [DISCIPLINA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
3. [ALUNO](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
4. BIMESTRE
5. TRABALHO
6. AVALIAÇÃO
7. NOTA
8. FREQUÊNCIA
9. SITUAÇÃO

### REGRAS DE NEGÓCIO
**(RN1)** Valida dados do Aluno
 - Sistema deve confirmar as informações de login e senha do aluno
 - Se o aluno não estiver cadastrado o sistema deve solicitar que o aluno efetue o cadastro.

**(RN2)** Valida se o aluno esta vinculado a disciplina
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a disciplina o sistema deve informar e solicitar o cadastro da disciplina.
[Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)

**(RN3)** Valida se existem notas cadastradas para o aluno
- Sistema não deve permitir a consulta caso não hajam notas válidas cadastradas para o aluno.

**(RN4)** Validar frequência do Aluno
- Sistema deve validar se a frequência do aluno.

**(RN5)** Validar média do Aluno
- Sistema deve Validar média do aluno.
