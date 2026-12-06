# Proposta: SELinux ativo por padrão nas edições do Lyra OS

## Por quê

Pedido do mantenedor em 06/12/2026: o SELinux deve vir ativo por padrão nas
próximas ISOs, em todas as edições.

Hoje o Lyra OS não tem nenhum controle de acesso obrigatório (MAC) funcionando.
O kernel do Leap 16.1 traz o SELinux na lista de LSMs, mas a receita usa
`patternType="onlyRequired"` e não declara a política. A ISO sai sem
`selinux-policy-targeted`, sem `/etc/selinux/config` e sem as ferramentas. O
AppArmor também não está ativo. O openSUSE Leap 16 adotou o SELinux como MAC
padrão. Seguir a base é o caminho indicado pela regra "Lapidação sobre o
openSUSE" do `AGENTS.md`.

Sem MAC, um serviço comprometido (rede, `vegad`, helpers via `pkexec`) fica
limitado só pelas permissões Unix. A capacidade `security-diagnostics`
(`add-security-review`) já reporta o modo do SELinux e aguarda um ADR da edição
para tratar `disabled` como achado. O controle parental
(`lyraos-desktop/docs/parental-protection-boundary.md`) também depende de uma
política qualificada.

## O que muda

1. **Receita KIWI do Desktop (GNOME) e do Server:** declarar explicitamente
   `patterns-base-selinux`, `selinux-policy-targeted`, `policycoreutils`,
   `policycoreutils-python-utils`, `audit` e `selinux-autorelabel`. A imagem é
   construída com a política completa e os arquivos rotulados.
2. **Modo:** a ISO instala o sistema em **permissive** no primeiro ciclo. A
   receita escreve o `/etc/selinux/config`; não se aceita o padrão `enforcing`
   que o scriptlet do `selinux-policy` cria. A troca para **enforcing** exige
   um ADR próprio por edição, depois dos critérios de qualificação do design.
3. **Gate de build:** a imagem falha se o `/etc/selinux/config` existir sem a
   política carregável correspondente, ou se a linha do kernel contiver
   `enforcing=1` antes do ADR de enforcing.
4. **Qualificação:** login gráfico e por TTY/SSH, `pkexec`/polkit, `sudo`,
   `snapper` (incluindo boot de snapshot e rollback), `zypper` com
   `rpm-plugin-selinux`, Flatpak, libvirt (`lyra-vms`), `vegad` e os helpers
   `lyra-*` sem negações AVC nos cenários do design.
5. **Máquinas já instaladas:** a atualização NÃO ativa o SELinux. Quem quiser
   segue um procedimento documentado de adesão. O procedimento já foi
   exercitado na máquina do mantenedor, com os problemas registrados no design.

## Edições

- **Desktop (GNOME):** `lyraos-desktop`.
- **Server:** `lyraos-server`.
- **KDE Plasma e XFCE:** fora. Foram abandonados pela ADR 0018
  (`lyraos-desktop/docs/adr/0018-abandon-kde-xfce.md`) e seus repositórios estão
  arquivados. Se forem retomados, herdam esta proposta.

## Fora do escopo

- Domínios confinados para usuários (`user_u`, `xguest_u`) e o domínio do
  controle parental: continuam na trilha de
  `parental-protection-boundary.md`. Esta proposta só entrega a base
  (política `targeted`, usuários em `unconfined_u`).
- Política própria para o `vegad` e os helpers do Lyra, além do necessário
  para não gerar negações. Um módulo dedicado, se fizer falta, vira proposta
  separada.
- Ativar o SELinux por atualização em máquinas existentes.
- Trocar para AppArmor.

## Impacto

- **Ciclo:** a 16.1 está em `stage = "release"` (Desktop e Server). Pelo
  `AGENTS.md`, esta é uma mudança de arquitetura e de segurança e entra no
  **próximo ciclo**, passando por Alpha, Beta e RC. Não entra numa reconstrução
  da 16.1.
- **Primeiro boot:** se a imagem não sair rotulada, o `/.autorelabel` custa
  alguns minutos no primeiro boot, mais em discos btrfs com muitos snapshots.
- **Software de terceiros** instalado de repositórios de fornecedores que o
  Lyra habilita (VS Code, Cursor e outros): os pacotes não seguem a política
  do openSUSE e podem gerar negações; o modo permissive serve para levantá-las.
- **Principal risco:** um `/etc/selinux/config` em enforcing sem política
  completa pode congelar o boot. Esse estado apareceu na adesão manual de
  06/12/2026 (corrigido antes do reboot); o gate de build e o procedimento de
  adesão tratam isso.
