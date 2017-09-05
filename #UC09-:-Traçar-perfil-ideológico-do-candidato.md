## #UC09 : Traçar perfil ideológico do candidato

**Descrição:** O sistema irá traçar o perfil ideológico dos candidatos com base nas votações deles nas proposições. Já os candidatos que nunca participaram de votações deverão responder um questionário para formarem dados referentes aos seus posicionamentos políticos.

**Ator principal:** Sistema.

**Pré-requisitos:** É necessário que o sistema disponha dos dados referentes às votações dos candidatos.

**Fluxo principal:**
1. O sistema acessa dados das votações do candidato.
2. O sistema cruza esses dados com dados dos tipos de perfis definidos por especialistas.
3. O sistema atribui um perfil ideológico ao candidato.
4. O caso de uso é encerrado.

**Fluxo alternativo:**
1. O sistema acessa dados das respostas dos candidatos que nunca votaram.
2. O sistema cruza esses dados com dados dos tipos de perfis definidos por especialistas.
3. O sistema atribui um perfil ideológico ao candidato.
4. O caso de uso é encerrado.

**Fluxo de exceção 01 - Dados não encontrados:**
1. O sistema tenta acessar dados das votações do candidato.
2. O sistema preenche esses da	dos com valores padrão que não pertencem ao conjunto de valores reais.
3. O sistema atribui um perfil padrão ao candidato.
4. O caso de uso é encerrado.

**Pós-condição:** O perfil ideológico do candidato terá sido criado.
