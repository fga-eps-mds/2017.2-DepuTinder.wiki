## #UC11 : Criar ranking dos candidatos.

**Descrição:** O sistema irá criar um ranking de candidatos para cada usuário com base nos perfis ideológicos deles.

**Ator principal:** Sistema.

**Pré-requisitos:** É necessário que o sistema disponha dos dados referentes aos perfis dos candidatos e usuários.

**Fluxo principal:** 
1. O sistema acessa dados dos perfis do usuário e dos candidatos.
2. O sistema relaciona os perfis.
3. O sistema cria uma lista com candidatos com perfil semelhante ao do usuário.
4. O sistema divide essa lista em grupos de acordo com o nível da porcentagem de compatibilidade entre usuário e candidatos.
5. O sistema exibe esses grupos em forma de ranking.
6. O caso de uso é encerrado.

**Fluxo Alternativo:** Este caso de uso não possui fluxo alternativo.

**Pós-condição:** O usuário obterá um ranking pessoal de candidatos com perfil semelhante ao dele.

