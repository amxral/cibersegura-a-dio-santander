# Projeto: Testes de força bruta com Kali Linux e Medusa

## 1. Objetivo

O objetivo deste projeto foi colocar em prática o que aprendi sobre reconhecimento de serviços, enumeração de usuários e ataques de força bruta, utilizando o Kali Linux e ambientes vulneráveis.

## 2. Ambiente utilizado

- Kali Linux
- Metasploitable 2
- DVWA
- VirtualBox

## 3. Reconhecimento de rede

Primeiramente, utilizei o Nmap para verificar a comunicação com a máquina alvo e identificar portas abertas e serviços em execução.

Comandos utilizados:

```bash
ping -c 3 IP_DO_ALVO
nmap -sV -p 21,22,23,80,445,139 IP_DO_ALVO
```

## 4. Testes com FTP

Utilizei o FTP para testar a conexão com o servidor e criei duas wordlists, uma com usuários e outra com senhas.

Depois, utilizei o Medusa para realizar testes de autenticação no serviço FTP.

## 5. Testes no DVWA

Utilizei o Medusa para automatizar tentativas de login no formulário do DVWA.

Durante os testes, observei as respostas da ferramenta e percebi a importância de confirmar se uma autenticação foi realmente bem-sucedida.

## 6. Testes com SMB

Utilizei o Enum4linux para coletar informações do serviço SMB e verificar possíveis usuários do sistema.

Também estudei o Password Spraying com o Medusa e utilizei o SMBClient para consultar os compartilhamentos disponíveis.

## 7. Medidas de prevenção

Algumas medidas que ajudam a evitar ataques desse tipo são:

- Utilizar senhas fortes.
- Evitar senhas repetidas.
- Limitar tentativas de login.
- Implementar autenticação em duas etapas.
- Monitorar tentativas de acesso.
- Desativar serviços desnecessários.

## 8. Conclusão

Com esse projeto, consegui colocar em prática os conhecimentos adquiridos durante o curso, utilizando ferramentas como Nmap, Medusa e Enum4linux.

Aprendi a identificar serviços, criar wordlists, realizar testes de autenticação e entender melhor como funcionam os ataques de força bruta e Password Spraying.
