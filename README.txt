Prometeon 30.4

O que entrou:
- sistema completo funcional
- login com diagnóstico visível
- correção automática de perfil users/{uid} incompleto
- dashboard
- pendências
- geração de dia e semana
- reprocessamento de não concluídas
- materiais com importação CSV
- busca inteligente de materiais
- filtro técnico
- previsão semanal de materiais
- rules incluído

Bootstrap:
1. publicar firestore.rules
2. subir para GitHub Pages
3. criar o primeiro usuário
4. promover o primeiro usuário para gestor_global no Firestore
5. entrar novamente
6. cadastrar estrutura real ou usar dados teste

Limite técnico:
- o motor ainda roda no front-end
- para ambiente industrial mais rígido, o próximo passo é backend transacional
