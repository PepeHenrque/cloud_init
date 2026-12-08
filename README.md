# Prática Cloud-Init

Configuração de ambiente Ubuntu com **Cloud-Init** (`user-data`) para provisionamento automático de usuário administrador, Docker, Nginx e página web personalizada.

## Estrutura
- `user-data`: configuração `cloud-config` (atualização de pacotes, usuário `meu-usuario` com `sudo` sem senha e SSH, instalação de `nginx` e `docker.io`, página `/var/www/html/index.html`, `runcmd` e `final_message`).
- `Vagrantfile` e `cloud-init_setup.sh`: base do laboratório para execução via Vagrant + NoCloud.
- `evidencias/`: capturas de tela e registros das verificações.

## Verificações
```bash
cloud-init status --long
id meu-usuario
systemctl status nginx --no-pager
systemctl status docker --no-pager
ls -l /var/www/html/index.html
curl -I http://localhost
```
