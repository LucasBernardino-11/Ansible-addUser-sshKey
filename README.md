# Ansible-addUser-sshKey

📄 addUsuarios.yml
📌 Descrição

Playbook Ansible responsável por criação e provisionamento de usuários Linux, incluindo:

Criação da conta

Definição de senha

Inclusão em grupo padrão

Definição do shell (/bin/bash)

Criação do diretório .ssh

Implantação de chave pública (authorized_keys)

Playbook utilizado para provisionamento inicial de usuários em servidores Linux.

Compatível com Ansible 2.9+.

⚙️ Requisitos

Ansible 2.9 ou superior

Acesso SSH com privilégio sudo

Estrutura de chaves no controller conforme padrão:

/keys/<usuario>/.ssh/authorized_keys

Exemplo:

/keys/joao/.ssh/authorized_keys
📂 Estrutura Esperada
playbooks/
├── addUsuarios.yml
└── keys/
    └── usuario/
        └── .ssh/
            └── authorized_keys
🚀 Como utilizar
🔹 Criar usuário(s) com grupo padrão (suporte)
ansible-playbook addUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1","usuario2"] newpassword="SenhaForte@2026"'
🔹 Definir grupo personalizado
ansible-playbook addUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] group="sudo" newpassword="SenhaForte@2026"'
🔹 Executar em host específico
ansible-playbook addUsuarios.yml -i inventory.ini \
  --limit 192.168.1.10 \
  --extra-vars 'users=["usuario1"] newpassword="SenhaForte@2026"'
🔎 Modo Teste (Dry Run)
ansible-playbook addUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] newpassword="SenhaForte@2026"' \
  --check
🛡 Parâmetros Disponíveis
Variável	Obrigatória	Descrição
users	✅ Sim	Lista de usuários a serem criados
newpassword	✅ Sim	Senha inicial do usuário
group	❌ Não	Grupo a ser atribuído (padrão: suporte)
🔐 Segurança

Não versionar senhas reais no repositório.

Se a senha contiver $, utilizar \$ no shell.

Recomenda-se execução via pipeline ou ferramenta de orquestração (ex: Rundeck).

O playbook utiliza update_password: always, portanto executá-lo novamente altera a senha.

📋 Boas Práticas

Sempre utilizar --limit em produção.

Validar com --check antes de aplicar.

Manter as chaves SSH organizadas por usuário.

Garantir permissões corretas do diretório /keys.



📄 modUsuarios.yml
📌 Descrição

Playbook Ansible responsável por modificar parâmetros de usuários Linux existentes, permitindo alteração de:

Shell (padrão /bin/bash)

Comentário

Grupo primário

Grupos suplementares (sem remover os existentes)

Senha

Bloqueio / desbloqueio de login

Data de expiração da conta

Compatível com Ansible 2.9+.

⚙️ Requisitos

Ansible 2.9 ou superior

Acesso SSH com privilégios sudo

Usuário remoto com permissão de modificação de contas

🚀 Como utilizar
🔹 Alterar apenas o shell (padrão /bin/bash)
ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1","usuario2"]'
🔹 Alterar senha
ansible-playbook modUsuarios.yml -i inventory.ini --limit 192.168.1.10 \
  --extra-vars 'users=["usuario1"] newpassword="SenhaForte@2026"'

⚠️ Caso a senha contenha $, utilizar \$ para evitar interpretação do shell.

🔹 Adicionar a grupos suplementares
ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] add_groups="sudo,adm"'
🔹 Trocar grupo primário
ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] primary_group="suporte"'
🔹 Bloquear login
ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] lock=true'

Desbloquear:

--extra-vars 'users=["usuario1"] lock=false'
🔹 Definir data de expiração
ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"] expires="2026-12-31"'
🔎 Modo Teste (Dry Run)

Recomendado executar em modo validação antes de produção:

ansible-playbook modUsuarios.yml -i inventory.ini \
  --extra-vars 'users=["usuario1"]' --check
🛡 Boas práticas

Sempre utilizar --limit ao aplicar em produção.

Testar previamente com --check.

Não versionar senhas reais no repositório.

Preferir execução via pipeline ou Rundeck para auditoria.
