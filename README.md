# ansible-lab

Lab de Ansible com três VMs CentOS no VirtualBox: um controller e dois targets. O primeiro playbook instala o nginx nos targets, publica uma página, abre o firewall e confirma que o site responde.

Baseado no curso de Ansible para iniciantes da KodeKloud. O [lab original](https://github.com/kodekloudhub/learn-ansible-basics-beginners-course/tree/main/vagrant) cria as VMs com Vagrant e usa senha no inventory. Aqui as VMs foram clonadas de um template e o acesso é por chave SSH.

**Estado:** funcionando. Em 29/12/2026 o playbook configurou os dois targets (CentOS Stream 10), e a segunda execução deu `changed=0`.

## Máquinas

| VM | Hostname | IP |
|---|---|---|
| Ansible Controller | `ansible-controller` | 192.168.56.11 |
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

- **Adaptador 1:** a placa que já dá acesso à internet. O IP dela pode mudar com a rede, por isso o lab não depende dele.
- **Adaptador 2:** Host-only (rede `192.168.56.0/24`), para as VMs falarem entre si e com o Windows.

O MAC tem de ser diferente em cada VM. Se for igual, gere outro em *Avançado*.

### 2. Identidade, em cada VM

Clones podem herdar o mesmo `machine-id` e as mesmas chaves de host SSH do template. Compare `cat /etc/machine-id` nas três. Se for igual, rode nos dois targets, pela janela do VirtualBox (o controller pode manter o original):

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

### 4. Usuário `ansible`, nos dois targets

```bash
sudo useradd -m -G wheel ansible
sudo passwd ansible
```

O grupo `wheel` dá acesso ao `sudo`. Use a mesma senha nos dois targets, porque o `-K` só pergunta uma vez.

## Preparar o controller

No controller, com o seu usuário normal:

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

## Problemas resolvidos

| Sintoma | Causa | Solução |
|---|---|---|
| Controller e target2 com o mesmo `machine-id` | VMs clonadas do mesmo template | Gerar um novo `machine-id` nos targets |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` ao entrar no target1 pelo Windows | As chaves de host foram recriadas e o Windows guardava a antiga | Conferir o fingerprint na VM e rodar `ssh-keygen -R <ip>` no Windows, não na VM |
| A segunda placa não aparece no `ip -br addr` | Adaptador 2 ainda não ativado em host-only | Ativar com a VM desligada e escolher host-only |
| `ansible-galaxy` falha com `HTTP Code: 503` | O Ansible Galaxy estava indisponível | Instalar do GitHub: `ansible-galaxy collection install git+https://github.com/ansible-collections/ansible.posix.git,2.2.2` |
| `passwd: user 'ansible' does not exist` | Comando rodado no controller, e o usuário só existe nos targets | Rodar no target: `ssh -t <usuario>@<ip> sudo passwd ansible` |

## Próximos passos

- [x] Rede host-only, IP fixo e acesso por chave SSH
- [x] Rodar o playbook nas VMs
- [ ] Transformar o playbook numa role
- [ ] Guardar um segredo com Ansible Vault
- [ ] README em inglês
