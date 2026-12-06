# Design: SELinux ativo por padrão

## Ordem

Receita do Desktop → receita do Server → `vegad`/helpers (só se a
qualificação mostrar negações) → documentação e procedimento de adesão →
`security-diagnostics` (ADR que muda a severidade). Sem mudança de contrato
D-Bus.

## Evidência: adesão manual em 06/12/2026

Máquina do mantenedor: Acer Nitro AN515-57, Lyra OS 16.1 GNOME, kernel
6.12.0-160100.9, Secure Boot ligado, GTX 1650 com G07. Partida: kernel com
`selinux` na lista de LSMs (`/sys/kernel/security/lsm`), `/sys/fs/selinux`
montado com `enforce=0` e nenhuma política carregada nem `/etc/selinux/config`.

Comando: `zypper in patterns-base-selinux selinux-policy-targeted
policycoreutils-python-utils`, numa transação só, depois de um snapshot.

1. **Ordem do `rpm-plugin-selinux`.** O plugin entra na mesma transação e, ao
   instalar `selinux-policy-targeted`, falha em `selabel_open` porque
   `/etc/selinux/targeted/contexts/files/file_contexts` ainda não existe
   (`Plugin selinux: hook tsm_pre failed`). A transação é cancelada com 18 de 25
   pacotes já instalados e sem `%posttrans`.
2. **Configuração enforcing sem política.** O scriptlet do `selinux-policy`
   cria `/etc/selinux/config` com `SELINUX=enforcing` quando ele não existe.
   Nesse estado parcial, um reboot tentaria carregar uma política ausente em
   enforcing.
3. **PAM quebrado no estado parcial.** O mesmo scriptlet roda
   `pam-config -a --selinux`, e `pam_selinux` entra na pilha `common-session`.
   Sem contextos, ele registra `Unable to get valid context for root`; o
   `pkexec` aborta (`pam_conversation_function: code should not be reached`) e
   o `snapper` falha via D-Bus. O `sudo` em TTY continuou funcionando.
4. **Correção.** Instalar a política com o plugin desligado
   (`%__transaction_selinux %{nil}` num arquivo temporário em `/etc/rpm/`),
   reinstalar `selinux-policy` e `selinux-policy-targeted` com o plugin ligado
   para rodar os scriptlets pulados, fixar `SELINUX=permissive` e criar
   `/.autorelabel`. Resultado: política `policy.35` e `file_contexts` presentes,
   modo permissive, GRUB sem `enforcing=1`.

### Pós-reboot na mesma máquina (06/12/2026)

5. **Relabel ignorado no primeiro reboot.** Com `/.autorelabel` presente, o
   boot das 14:44 não rotulou nada: o initrd (03/12) era anterior ao
   `selinux-autorelabel` e não tinha o hook dracut `98selinux-microos`.
   Corrigido com `dracut -f`; no boot das 14:48 o relabel rodou
   (`/.autorelabel` removido, `/usr/bin/bash` com `shell_exec_t`). O
   procedimento de adesão e a receita precisam regenerar o initrd depois dos
   pacotes de política.
6. **Estado.** `sestatus`: habilitado, política `targeted` carregada, modo
   permissive. `pkexec` funciona (inclusive `lyra-driver-helper plan`, que
   detectou a G07) e o `snapper` voltou a criar snapshots (timeline das 15:00
   e o par pre/post de um `zypper in`).
7. **AVCs.** Oito negações no boot, todas do `vegad`, que não tem domínio
   próprio: o binário fica com `lib_t` e roda como `init_t`.
   - `init_t → gpg_exec_t:file { execute read open execute_no_trans }` e
     `init_t self:process setpgid`: o `vegad sync-trusted-keys`, que roda a
     cada boot, executa `/usr/bin/gpg`;
   - `init_t → rpm_var_cache_t:dir rmdir`: o systemd removendo `zypp.tmp`
     após o `vegad check-updates`.
   Em enforcing, a verificação de assinaturas do `vegad` falharia. Na máquina
   foi instalado um módulo local (`vegad_local`, via `audit2allow`); depois
   dele os timers do `vegad`, `zypper refresh`, `zypper in` real e o
   `lyra-driver-helper` via `pkexec` não geraram negações. O módulo libera o
   `init_t` inteiro e **não** vai para a imagem: a correção é a da tarefa 5.2.
   Registro também em `lyraos-desktop/docs/iso-fix-tracker.md` (SEL-01).
8. **Ainda não observado:** `vegad-first-update` (só no primeiro boot), ações
   do Vega GTK, instalação NVIDIA e `zypper up` com atualizações reais.

## Receita KIWI

- Pacotes explícitos no `<packages type="image">` (a receita usa
  `onlyRequired`): `patterns-base-selinux`, `selinux-policy-targeted`,
  `policycoreutils`, `policycoreutils-python-utils`, `audit`,
  `selinux-autorelabel`.
- **Ordem de instalação:** garantir que a política esteja completa antes que o
  `rpm-plugin-selinux` participe de uma transação. Opções, em ordem de
  preferência:
  1. instalar `selinux-policy` e `selinux-policy-targeted` no
     `<packages type="bootstrap">`, antes do plugin;
  2. se o KIWI não permitir, desligar o plugin só durante o build com o macro
     acima e removê-lo no `config.sh`, seguido de uma reinstalação dos pacotes
     de política.
  A opção escolhida precisa de evidência de build limpo (sem
  `tsm_pre failed` no log).
- **`config.sh`:** escrever `/etc/selinux/config` com `SELINUX=permissive` e
  `SELINUXTYPE=targeted`, conferir que o `pam-config --selinux` foi aplicado e
  que `/etc/default/grub` não tem `enforcing=1`.
- **Rotulagem:** o KIWI rotula a raiz quando encontra a política (setup de
  contextos de arquivo); confirmar no log do build. A ISO live roda em
  permissive. O sistema instalado precisa sair rotulado do instalador
  (`lyraos-desktop/installer`); se não for possível, criar `/.autorelabel` no
  destino e medir o custo do primeiro boot.
- **Linha do kernel:** nada a acrescentar enquanto `selinux` já estiver na
  lista de LSMs do kernel do Leap. Um teste de build confere
  `/sys/kernel/security/lsm` na VM.

## Gate de build

Um teste em `tests/` de cada edição falha se:

- `/etc/selinux/config` existir e `SELINUXTYPE` não tiver
  `/etc/selinux/<tipo>/policy/policy.*` e `contexts/files/file_contexts`;
- `SELINUX` for diferente de `permissive` antes do ADR de enforcing;
- `/etc/default/grub` ou a configuração do bootloader contiver `enforcing=1`
  ou `selinux=0`;
- algum `/etc/rpm/macros.*` desligar o `__transaction_selinux` na imagem final.

## Qualificação (por edição, na VM e em hardware físico)

Critério: nenhuma negação AVC (`ausearch -m avc -ts boot`) nos cenários abaixo,
em permissive, ou negações classificadas e resolvidas por rotulagem, boolean
ou módulo revisado. Seguir a regra de hardware físico do `AGENTS.md`: não
tratar a GTX 1650 do mantenedor como representativa.

Comum:
- boot da ISO live, instalação e primeiro boot do sistema instalado;
- login por TTY; `sudo`; `pkexec` (Lyra Driver, Vega); polkit;
- `zypper up` e `zypper in` com o `rpm-plugin-selinux` ativo;
- `snapper` (criação, boot de snapshot somente leitura e rollback): o snapshot
  precisa voltar com rótulos válidos;
- `vegad` e seus workers, `lyra-upgrade`, `lyra-downloads`;
- Secure Boot ligado e desligado.

Desktop (GNOME):
- GDM e sessão Wayland, incluindo o problema já registrado de contexto pendente
  nos hooks de root (`docs/evidence/parental-gdm/`);
- Flatpak (Flathub), portais, `lyra-vms`/libvirt, NVIDIA via Lyra Driver
  (G06 e G07), suspensão e hibernação;
- aplicativos de terceiros dos repositórios de fornecedores que o Lyra
  habilita (VS Code, Cursor e outros).

Server:
- SSH com senha e chave, `vega-web`, backups do Vega (`restic`), contêineres
  se a edição os oferecer.

## Máquinas instaladas (adesão)

Sem ativação por atualização. Procedimento documentado (Desktop e Server),
derivado da evidência acima:

1. snapshot;
2. `zypper in` da política com o plugin desligado só nessa transação;
3. reinstalar a política com o plugin ligado;
4. `SELINUX=permissive`, `/.autorelabel`, `dracut -f` (o initrd precisa do
   hook de relabel), reboot;
5. revisar AVCs antes de qualquer mudança de modo.

Nunca deixar `/etc/selinux/config` em enforcing com política incompleta. Se o
Vega ganhar um botão para isso, a proposta é outra.

## Promoção a enforcing

ADR por edição, depois de pelo menos um ciclo Beta inteiro em permissive sem
negações abertas nos cenários acima, com plano de reversão testado.

## Reversão

- **Receita:** voltar a tag anterior da edição no OBS (staging = release).
- **Máquina:** `SELINUX=permissive` (ou `selinux=0` na linha do kernel, uma
  vez, pelo GRUB) e rollback pelo snapshot anterior à adesão.
