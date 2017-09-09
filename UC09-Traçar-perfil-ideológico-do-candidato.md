## Cenários válidos

### TC01 - Cruzar dados do candidato com os perfis definidos

**Descrição:** Este caso deverá certificar que o sistema consiga traçar o perfil ideológico do candidato que votou nas proposições. Esta representação ideológica deverá ser feita com base em perfis determinados por especialistas da área política.

**Pré-condições:** Ter acesso aos dados das votações e ter os perfis definidos.

**Pós-condições:** O perfil ideológico do candidato é criado.

**Dados necessários:** Dados do candidato e perfil definido.

## Cenários Inválidos

### TC01 - Dados das votações não encontrados

**Descrição:** Este caso certifica que, ao tentar acessar dados das votações não existentes, o sistema preencha os campos  com  valores nulos. 

**Pré-condições:** O sistema tenta acessar os dados das votações do candidato.

**Pós-condições:** O sistema preenche esses dados com valores padrão e atribui um perfil padrão à esse candidato.

**Dados necessários:** Atributos do candidato.
