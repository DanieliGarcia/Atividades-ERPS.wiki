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
07. O sistema permite que o usuário veja em consulta os detalhes da nota
08. O Usuário seleciona a consulta de qual nota quer detalhada
09. O sistema exibe o detalhamento da nota.
10. O sistema apresenta a descrição e os detalhes do trabalho ou avaliação cadastrados.
11. O sistema apresenta a observação caso tenha sido digitada no momento em que a nota foi digitada.
12. O Usuário pode solicitar a reavaliação do trabalho ou avaliação.
13. O sistema exibe uma tela de confirmação da solicitação e prazo para que a solicitação seja concluída
14. O Usuário pode escolher a opção de confirmar a solicitação ou de cancelar a solicitação. 
15. O sistema fecha a tela de consulta de notas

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

### ESTRUTURA DE DADOS
**ENTURMAÇÃO**
1. [TURMA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
2. [DISCIPLINA](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)
3. [ALUNO](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Turmas)
3. DATA
4. FUNCIONÁRIO
5. BIMESTRE
6. ATIVIDADE
7. NOTA
8. OBSERVAÇÃO

### REGRAS DE NEGÓCIO
**(RN1)** Valida se o aluno esta vinculado a turma
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a turma o sistema deve informar e solicitar a enturmação.
[Enturmar Aluno](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Enturmar-Aluno)


**(RN2)** Valida se o aluno esta vinculado a disciplina
 - Sistema deve consultar o vinculo do aluno com turma
 - Se o aluno não estiver vinculado a disciplina o sistema deve informar e solicitar o cadastro da disciplina.
[Cadastrar Disciplina](https://github.com/DanieliGarcia/Atividades-ERPS/wiki/Cadastrar-Disciplinas)

**(RN3)** Valida os trabalhos cadastrados para a disciplina
- Sistema não deve permitir a digitação da nota caso não tenha trabalho cadastrado para a disciplina.

**(RN4)** Valida se a data de digitação é permitida
- Sistema não deve permitir a digitação da nota caso o prazo de digitação esteja expirado. 

**(RN5)** Valida se a nota digitada não é nula
- Sistema não deve permitir a confirmação da nota digitada se o campo estiver em branco.
3. Sistema exibe as opções 
4. Aluno escolhe a opção _"Consultar notas"_
5. Sistema exibe uma tela de filtragem
6. Aluno escolhe o ano letivo
7. Sistema exibe as disciplinas do curso 
8. Aluno escolhe a disciplina que deseja saber a nota
9. Sistema mostra a média do aluno naquela disciplina
10. Sistema valida a aprovação do aluno RN2 - Situação do aluno
11. Aluno clica na disciplina e escolhe a opção que deseja: _"Notas dos Trabalhos"_ ou _"Notas Avaliações"
12. Sistema redimensiona para a página que o aluno escolher para o detalhamento da nota
13. Aluno aperta o botão _"Sair"_


> ### ESTRUTURA DE DADOS
**(ED1) Boletim do Aluno**
- **1.1** [Turma](Cadastrar_Turma)
- **1.1** [Aluno](Cadastrar_Aluno)
- **1.1** Data
- **1.1** Bimestre
- **1.1** Tipo Avaliação
- **1.1** Nota
- **1.1** Frequência
- **1.1** Situação do Aluno: Aprovado ou Reprovado

> ### REGRAS DE NEGÓCIO
**(RN1)** Validar dados do aluno
- Sistema valida se os dados preenchidos são de um aluno cadastrado 

**(RN2)** Validar situação do aluno
- Sistema valida se a média das notas for >= 7.0, o aluno esta _"Aprovado"_
- Sistema valida se a média das notas for < 7.0, o aluno esta _"Em exame"_
