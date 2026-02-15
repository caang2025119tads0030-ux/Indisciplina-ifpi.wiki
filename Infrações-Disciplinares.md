# 1. Visão Geral
O modelo de classes foi projetado para representar as principais entidades e seus relacionamentos no processo de gestão de infrações. A estrutura utiliza herança (Generalização) para agrupar papéis de usuários e associações para conectar as diferentes partes do fluxo, desde o registro da infração até sua conclusão.

# 2. Diagrama de Classes
O diagrama abaixo oferece uma representação visual do modelo.

<img width="991" height="737" alt="Diagrama cardinalidademandar drawio" src="https://github.com/user-attachments/assets/e60e7bf8-7cfa-4fb8-a8cb-cd9dc06fecae" />



# 3. Catálogo de Classes
A seguir, uma descrição detalhada de cada classe, suas responsabilidades e atributos principais.

|Classe|Descrição|Atributos Principais|
|------|---------|--------------------|
|Pessoa|Superclasse abstrata que representa qualquer pessoa que interage com o sistema.|Nome, email, telefone,cpf|
|Aluno|Subclasse de Pessoa. Representa o estudante que cometeu a infração.|matricula, turma|
|Coordenador|Subclasse de pessoa. Respónsavel por aplicar penalidades e gerenciar ocorrência.|setor|
|Infração|Representa o registro de uma ocorrência disciplinar.|tipo, descrição, data, gravidade|

# 4. Dicionário de Dados
Esta seção detalha os atributos de cada classe, incluindo tipo de dado, descrição e regras de negócio.

|Classe|Atributo|Tipo|Descrição|Regras/Restrições|
|------|--------|----|---------|-----------------|
|Pessoa|nome|String(100)|Nome completo da pessoa.|Obrigatório|
||email|String(100)|Email para login e notificações.|Obrigatório,Único|
||||||
|Aluno|matricula|String(50)|Matrícula única do aluno.|Chave primária|
||||||
|Infração|tipo|String(50)|Tipo da infração cometida.|obrigatorio|
||||||
|Infração|descrição|String(50)|detalhamento da ocorrência.|obrigatorio|
||||||
|Infração|data|date|data da ocorrência.|obrigatorio|
||||||
|Infração|gravidade|String(50)|classificação da infração.|obrigatorio|
||||||

