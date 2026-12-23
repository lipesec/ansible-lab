# ansible-lab

Lab de Ansible com três VMs CentOS no VirtualBox: um controller e dois targets. O primeiro playbook instala o nginx nos targets, publica uma página, abre o firewall e confirma que o site responde.

Baseado no curso de Ansible para iniciantes da KodeKloud. O [lab original](https://github.com/kodekloudhub/learn-ansible-basics-beginners-course/tree/main/vagrant) cria as VMs com Vagrant e usa senha no inventory. Aqui as VMs foram clonadas de um template e o acesso é por chave SSH.

**Estado:** em construção. O código passou no `ansible-lint`, mas ainda não foi executado nas VMs.

## Máquinas

| VM | Hostname | IP |
|---|---|---|
| Ansible Controller | `controller` | 192.168.56.11 |
| Target 1 | `target1` | 192.168.56.12 |
| Target 2 | `target2` | 192.168.56.13 |

## Estrutura

```
ansible.cfg              inventory padrão e usuário remoto
inventory.ini            os dois targets
requirements.yml         collection ansible.posix (módulo firewalld)
playbooks/nginx.yml      instala e configura o nginx
playbooks/templates/     página e configuração do site (Jinja2)
```

## Preparar as VMs

### 1. Rede no VirtualBox

Com as VMs desligadas, em *Configurações > Rede* de cada uma:

- **Adaptador 1:** NAT, para acesso à internet.
- **Adaptador 2:** Host-only (rede `192.168.56.0/24`), para as VMs falarem entre si e com o Windows.

O MAC tem de ser diferente em cada VM. Se for igual, gere outro em *Avançado*.

### 2. Identidade, em cada VM

Clones podem herdar o mesmo `machine-id` e as mesmas chaves de host SSH do template. Compare `cat /etc/machine-id` nas três. Se for igual, rode em cada clone, pela janela do VirtualBox:

```bash
sudo rm -f /etc/machine-id /etc/ssh/ssh_host_*
sudo systemd-machine-id-setup
sudo reboot
```

### 3. Hostname e IP fixo, em cada VM

Veja o nome da segunda interface com `ip -br link`. No VirtualBox costuma ser `enp0s8`. Troque o hostname e o IP conforme a tabela:

```bash
sudo hostnamectl set-hostname target1
sudo nmcli con add type ethernet con-name lab ifname enp0s8 ipv4.method manual ipv4.addresses 192.168.56.12/24
sudo nmcli con up lab
```

### 4. Usuário `ansible`, em cada VM

```bash
sudo useradd -m -G wheel ansible
sudo passwd ansible
```

O grupo `wheel` dá acesso ao `sudo`. Use a mesma senha nos dois targets, porque o `-K` só pergunta uma vez.

## Preparar o controller

Entre no controller como `ansible`:

```bash
sudo dnf install -y ansible-core git
ssh-keygen -t ed25519
ssh-copy-id ansible@192.168.56.12
ssh-copy-id ansible@192.168.56.13
git clone https://github.com/lipesec/ansible-lab.git
cd ansible-lab
ansible-galaxy collection install -r requirements.yml
```

A chave privada fica só no controller. O `ssh-copy-id` envia a pública.

## Rodar

Testar a conexão:

```bash
ansible targets -m ping
```

Aplicar o playbook (`-K` pede a senha do `sudo`):

```bash
ansible-playbook playbooks/nginx.yml -K
```

Depois abra `http://192.168.56.12` e `http://192.168.56.13` no Windows.

Rode o playbook uma segunda vez. O esperado é `changed=0`: isso é idempotência.

## Próximos passos

- [ ] Rodar nas VMs e registrar aqui os erros encontrados e as soluções
- [ ] Transformar o playbook numa role
- [ ] Guardar um segredo com Ansible Vault
- [ ] README em inglês
