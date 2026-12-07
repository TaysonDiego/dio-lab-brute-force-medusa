# 🛡️ Simulação de Ataques de Força Bruta e Password Spraying com Kali Linux e Medusa

Projeto desenvolvido como parte do desafio prático da **DIO (Digital Innovation One)**, com o objetivo de explorar técnicas de enumeração e ataques de força bruta em ambiente controlado para compreender vulnerabilidades e propor medidas de mitigação.

---

## 🖥️ Ambiente de Testes

* **Máquina Atacante:** Kali Linux
* **Máquina Alvo:** Metasploitable 2 (`192.168.56.101`)
* **Configuração de Rede:** VirtualBox em modo *Host-Only* (rede interna isolada)
* **Ferramentas Utilizadas:** `enum4linux`, `medusa` e `smbclient`

---

## 🚀 Passo a Passo da Execução (Cenário SMB)

### 1. Enumeração de Usuários com `enum4linux`
Para evitar tentativas às cegas, o primeiro passo foi enumerar informações e contas válidas do serviço SMB no alvo:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```
*(Evidência: `images/01-enum4linux-execucao.png`)*

Analisando a saída gerada (`less enum4_output.txt`), foram identificados diversos usuários locais do sistema, incluindo contas como `user`, `msfadmin`, `postgres`, `mysql`, `service`, entre outros.
*(Evidência: `images/02-enum4linux-usuarios.png`)*

---

### 2. Criação das Wordlists Personalizadas
Com base nos usuários enumerados, foram criadas duas listas simples para executar a técnica de **Password Spraying** (testar poucas senhas comuns contra vários usuários, reduzindo o risco de bloqueio de conta):

```bash
echo -e "user\nmsfadmin\nadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcome123\nmsfadmin" > senhas_spray.txt
```
*(Evidência: `images/03-criacao-wordlists.png`)*

---

### 3. Ataque de Password Spraying com `medusa`
Utilizando o módulo `smbnt` do Medusa, foi disparado o teste automatizado contra o IP do Metasploitable 2:

```bash
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```
*(Evidência: `images/04-medusa-comando.png`)*

* **Resultado Obtido:** O Medusa identificou com sucesso uma credencial válida:
  * **Usuário:** `msfadmin`
  * **Senha:** `msfadmin`
  * **Status:** `[SUCCESS (ADMIN$ - Access Allowed)]`
*(Evidência: `images/05-medusa-sucesso.png`)*

---

### 4. Validação do Acesso com `smbclient`
Para comprovar a vulnerabilidade e verificar os diretórios compartilhados acessíveis com a credencial obtida:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```
Após inserir a senha `msfadmin`, foi possível listar todos os compartilhamentos ativos na rede (`print$`, `tmp`, `opt`, `IPC$`, `ADMIN$`, `msfadmin`), confirmando o comprometimento do serviço Samba (`Samba 3.0.20-Debian`).
*(Evidência: `images/06-smbclient-validacao.png`)*

---

## 🛡️ Medidas de Mitigação e Prevenção

Para proteger ambientes reais contra os ataques simulados neste laboratório, recomenda-se:

1. **Política de Senhas Fortes:** Proibir senhas padrão, previsíveis ou iguais ao nome de usuário (`msfadmin:msfadmin`), exigindo complexidade mínima e rotação periódica.
2. **Bloqueio de Conta (Account Lockout):** Configurar políticas para bloquear temporariamente contas após um número limite de tentativas falhas consecutivas.
3. **Desativar Sessões Nulas (Null Sessions):** Restringir o acesso anônimo ao protocolo SMB/RPC para impedir que ferramentas como o `enum4linux` listem usuários da rede.
4. **Atualização de Protocolos:** Desativar o **SMBv1** (obsoleto e inseguro, visto nos logs de reconexão) e manter o serviço Samba atualizado.
5. **Monitoramento e IDS/IPS:** Implementar ferramentas como *Fail2Ban* ou regras de SIEM para detectar e bloquear IPs que realizam múltiplas requisições de autenticação em curto intervalo.

---

## ⚠️ Aviso Legal
Este projeto tem fins estritamente educacionais. Todos os testes foram realizados em ambiente virtualizado, isolado e controlado.
