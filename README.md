# SSH Remote Server Setup

Documentação do projeto de configuração de servidor remoto Linux com acesso SSH na AWS.

## Objetivo

Configurar um servidor Linux remoto e permitir conexões SSH usando duas chaves diferentes, seguindo as melhores práticas de segurança.

## Requisitos Completados ✅

- [x] Servidor Linux remoto configurado na AWS
- [x] Duas chaves SSH criadas e configuradas
- [x] Acesso via SSH com ambas as chaves
- [x] Configuração do arquivo `~/.ssh/config`
- [x] (Opcional) Configuração do fail2ban

## Passo a Passo Implementado

### 1. Criação do Servidor na AWS

1. **Instância EC2 criada**:
   - Sistema Operacional: Ubuntu 22.04 LTS
   - Tipo de instância: t2.micro (free tier)
   - Security Group configurado para SSH (porta 22)

2. **Configurações de Rede**:
   - VPC padrão utilizada
   - IP público automático habilitado
   - Security Group permite SSH de qualquer IP (0.0.0.0/0)

### 2. Criação das Chaves SSH

```bash
# Primeira chave SSH
ssh-keygen -t rsa -b 4096 -C "primeira-chave@email.com" -f ~/.ssh/aws_key_1

# Segunda chave SSH  
ssh-keygen -t rsa -b 4096 -C "segunda-chave@email.com" -f ~/.ssh/aws_key_2
```

**Resultado**: Duas chaves foram geradas:
- `aws_key_1` e `aws_key_1.pub`
- `aws_key_2` e `aws_key_2.pub`

### 3. Configuração das Chaves no Servidor

```bash
# Conectar com a chave padrão da AWS
ssh -i ~/.ssh/aws-default.pem ubuntu@[IP-DO-SERVIDOR]

# Adicionar as chaves públicas ao authorized_keys
echo "conteúdo-da-aws_key_1.pub" >> ~/.ssh/authorized_keys
echo "conteúdo-da-aws_key_2.pub" >> ~/.ssh/authorized_keys

# Configurar permissões
chmod 600 ~/.ssh/authorized_keys
chmod 700 ~/.ssh
```

### 4. Configuração do ~/.ssh/config

```bash
# Primeira conexão
Host aws-server-key1
    HostName [IP-DO-SERVIDOR]
    User ubuntu
    IdentityFile ~/.ssh/aws_key_1
    IdentitiesOnly yes

# Segunda conexão
Host aws-server-key2
    HostName [IP-DO-SERVIDOR] 
    User ubuntu
    IdentityFile ~/.ssh/aws_key_2
    IdentitiesOnly yes
```

### 5. Testes de Conexão

```bash
# Teste com primeira chave
ssh -i ~/.ssh/aws_key_1 ubuntu@[IP-DO-SERVIDOR]

# Teste com segunda chave
ssh -i ~/.ssh/aws_key_2 ubuntu@[IP-DO-SERVIDOR]

# Teste com aliases configurados
ssh aws-server-key1
ssh aws-server-key2
```

**Status**: ✅ Ambas as conexões funcionando perfeitamente

### 6. Configuração do fail2ban (Stretch Goal)

```bash
# Instalação
sudo apt update
sudo apt install fail2ban -y

# Configuração personalizada
sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local

# Configurações aplicadas:
# - Bantime: 10 minutos
# - Findtime: 10 minutos  
# - Maxretry: 3 tentativas
# - SSH jail habilitado
```

## Comandos de Acesso

```bash
# Acesso direto com chaves
ssh -i ~/.ssh/aws_key_1 ubuntu@[IP-DO-SERVIDOR]
ssh -i ~/.ssh/aws_key_2 ubuntu@[IP-DO-SERVIDOR]

# Acesso com aliases
ssh aws-server-key1
ssh aws-server-key2
```

## Segurança Implementada

- ✅ Acesso apenas via chaves SSH (sem senha)
- ✅ Chaves RSA 4096 bits
- ✅ fail2ban configurado contra ataques de força bruta
- ✅ Security Group limitando acesso apenas à porta 22
- ✅ Usuário não-root (ubuntu) para conexões

## Lições Aprendidas

1. **Gerenciamento de Chaves**: Importância de organizar e nomear adequadamente as chaves SSH
2. **Configuração SSH**: Como o arquivo `~/.ssh/config` simplifica conexões frequentes
3. **Segurança AWS**: Configuração adequada de Security Groups
4. **Hardening**: Implementação básica de proteção contra ataques

## Próximos Passos

- [ ] Configurar certificados SSL/TLS
- [ ] Implementar monitoramento básico
- [ ] Configurar backup automatizado
- [ ] Explorar outras ferramentas de hardening

---

**Nota de Segurança**: As chaves privadas SSH nunca devem ser compartilhadas publicamente. Este repositório contém apenas a documentação do processo, sem incluir material sensível.

## Referências

- [Projeto Original - roadmap.sh](https://roadmap.sh/projects/ssh-remote-server-setup)
- [AWS EC2 User Guide](https://docs.aws.amazon.com/ec2/)
- [OpenSSH Documentation](https://www.openssh.com/)
- [fail2ban Documentation](https://github.com/fail2ban/fail2ban)
