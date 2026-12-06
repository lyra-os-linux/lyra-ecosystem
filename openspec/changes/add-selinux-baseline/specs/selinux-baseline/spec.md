# Base SELinux das edições

## ADDED Requirements

### Requirement: Política incluída na imagem
A ISO do Desktop e a do Server DEVEM incluir `selinux-policy-targeted`,
`patterns-base-selinux`, `policycoreutils`, `policycoreutils-python-utils`,
`audit` e `selinux-autorelabel`, com a política completa instalada.

#### Scenario: conteúdo da imagem
- **WHEN** o teste de build inspeciona a raiz da imagem
- **THEN** existem `/etc/selinux/targeted/policy/policy.*` e `/etc/selinux/targeted/contexts/files/file_contexts`

#### Scenario: build sem falha do plugin
- **WHEN** o log do build do KIWI é analisado
- **THEN** não contém `tsm_pre failed` nem `selabel_open`

### Requirement: Modo permissive até o ADR de enforcing
ENQUANTO não houver ADR de enforcing para a edição, o sistema instalado DEVE
iniciar com `SELINUX=permissive` e `SELINUXTYPE=targeted`, e a configuração
do bootloader NÃO DEVE conter `enforcing=1` nem `selinux=0`.

#### Scenario: primeiro boot
- **WHEN** o sistema instalado termina o primeiro boot
- **THEN** `getenforce` responde `Permissive` e a política `targeted` está carregada

### Requirement: Configuração sem política é rejeitada
SE `/etc/selinux/config` existir sem a política e os contextos do
`SELINUXTYPE` indicado, ENTÃO o build DEVE falhar.

#### Scenario: política removida da receita
- **WHEN** a receita traz `/etc/selinux/config` mas não `selinux-policy-targeted`
- **THEN** o gate de build falha com mensagem que cita a política ausente

### Requirement: Imagem sem desvio do plugin
A imagem final NÃO DEVE conter macro do rpm que desligue
`__transaction_selinux`.

#### Scenario: macro temporário esquecido
- **WHEN** o teste de build procura `__transaction_selinux` em `/etc/rpm/`
- **THEN** não encontra nenhuma definição

### Requirement: Operações de sistema sem negações
QUANDO os cenários de qualificação do design são executados em permissive,
login, `sudo`, `pkexec`, `snapper`, `zypper` e `vegad` DEVEM concluir e
`ausearch -m avc -ts boot` NÃO DEVE mostrar negações sem classificação.

#### Scenario: pkexec com SELinux
- **WHEN** a conta administradora autoriza uma ação do Lyra Driver pelo polkit
- **THEN** o helper roda como root e não há negação AVC nova

#### Scenario: rollback do snapper
- **WHEN** o sistema inicia num snapshot somente leitura e faz rollback
- **THEN** o boot seguinte termina em permissive, sem relabel completo e sem negação AVC nova

### Requirement: Atualização não ativa o SELinux
QUANDO uma máquina 16.1 sem SELinux recebe atualizações, o sistema NÃO DEVE
instalar a política nem criar `/etc/selinux/config`.

#### Scenario: zypper up numa 16.1 sem SELinux
- **WHEN** `zypper up` roda numa máquina 16.1 sem política
- **THEN** `/etc/selinux/config` continua ausente e a pilha PAM não contém `pam_selinux`
