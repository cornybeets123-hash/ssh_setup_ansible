# Secure SSH setup (Ansible)

Installs and hardens OpenSSH, fail2ban and ufw on a local Debian-family machine
and creates an unprivileged (no sudo) SSH user. **sshd is never started**: it is
enforced stopped and disabled; you start it yourself. The same applies to `tailscaled`.

## Inputs (no defaults, except the optional ones marked)
| Var | Meaning |
|---|---|
| `ssh_port` | 1024-65535, not 22 |
| `ssh_user`, `ssh_group` | user and group name (not root) |
| `tailscale_only` | `true`: install Tailscale (not started) and open the ssh port only on `tailscale0`; `false`: public, Tailscale not installed |
| `tailscale_port` | optional, default 41641 (UDP), only used when `tailscale_only`; set as the `tailscaled` port and opened in ufw |
| `ssh_user_password` | min 12 chars |
| `create_ssh_user` | optional, default `true`; `false` skips creating the user (then `ssh_user` and `ssh_user_password` are not needed; the group is still created) |
| `ssh_group_include_all` | optional, default `false`; `true` adds every other regular account (UID 1000-59999) to `ssh_group` so they can ssh in |

Setup:
```
ansible-galaxy collection install -r requirements.yml
cp inventory/group_vars/all/vars.yml.example  inventory/group_vars/all/vars.yml
cp inventory/group_vars/all/vault.yml.example inventory/group_vars/all/vault.yml
ansible-vault encrypt inventory/group_vars/all/vault.yml
```
Anything not set in those files is prompted for (password hidden), or pass `-e`.

## Run
```
ansible-playbook site.yml -K --ask-vault-pass
```
`-K` is the sudo password for your own account. Each playbook also runs alone:
`00_preflight` (validate) → `10_packages` → `20_user` → `30_sshd_config` →
`35_tailscale` (only if `tailscale_only`) → `40_firewall` → `50_fail2ban` → `60_verify`.

## Start ssh yourself
On Ubuntu/Mint 24.04 the socket listens: `sudo systemctl enable --now ssh.socket`
(or `ssh.service`). Re-running the playbooks stops and disables it again.

## Notes
- Password login is on (root login off, `AllowGroups` restricts to your group); fail2ban bans repeat failures.
- When `tailscale_only` is true, Tailscale is installed from the official apt repo but **tailscaled is never started or enabled**. Start it yourself: `sudo systemctl enable --now tailscaled && sudo tailscale up`. Re-running stops and disables it again. Enabling ufw can drop an existing SSH session.
- Firewall role supports ufw (Debian family) only.

## License

[MIT](LICENSE)
