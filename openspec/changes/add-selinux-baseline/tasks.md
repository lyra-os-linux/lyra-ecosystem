# Tarefas

## 1. Decisões
- [x] 1.1 Mantenedor pede SELinux padrão em todas as edições via OpenSpec (06/12/2026)
- [x] 1.2 Edições: Desktop (GNOME) e Server; KDE e XFCE fora pela ADR 0018
- [ ] 1.3 Mantenedor valida esta proposta e o ciclo de destino (próximo ciclo, Alpha)
- [ ] 1.4 Escolher a ordem de instalação da política no KIWI (bootstrap ou macro temporário)

## 2. Evidência
- [x] 2.1 Adesão manual na máquina do mantenedor até permissive com relabel agendado (06/12/2026)
- [x] 2.2 Anexar o pós-reboot dessa máquina: `sestatus`, `pkexec`, `snapper`, AVCs (06/12/2026)
- [ ] 2.3 Reproduzir a falha do `rpm-plugin-selinux` numa VM limpa e registrar o log

## 3. lyraos-desktop
- [ ] 3.1 Pacotes SELinux explícitos em `kiwi/config.xml`
- [ ] 3.2 `config.sh`: `SELINUX=permissive`, `SELINUXTYPE=targeted`, PAM conferido
- [ ] 3.3 Gate de build em `tests/`
- [ ] 3.4 Rotulagem: ISO live e sistema instalado (instalador)
- [ ] 3.5 Qualificação em VM e em hardware físico (cenários do design)

## 4. lyraos-server
- [ ] 4.1 Pacotes SELinux explícitos em `kiwi/config.xml`
- [ ] 4.2 `config.sh`: modo permissive e PAM conferido
- [ ] 4.3 Gate de build em `tests/`
- [ ] 4.4 Qualificação (SSH, `vega-web`, backups)

## 5. vegad e helpers
- [ ] 5.1 Levantar AVCs de `vegad`, workers, `lyra-driver-helper` e `lyra-upgrade`
- [ ] 5.2 Resolver por rotulagem ou boolean; módulo próprio só com proposta separada

## 6. Documentação
- [ ] 6.1 Procedimento de adesão para máquinas 16.1 (Desktop e Server)
- [ ] 6.2 Notas de versão do ciclo

## 7. Diagnóstico de segurança
- [ ] 7.1 ADR por edição para a severidade de `disabled`/`permissive` em `security-diagnostics`

## 8. Enforcing (fora deste ciclo, depende de ADR)
- [ ] 8.1 ADR de enforcing por edição após um ciclo Beta sem negações abertas
