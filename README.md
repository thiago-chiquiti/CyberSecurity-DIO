# CyberSecurity-DIO
Repositório de projetos do curso de cyber segurança da DIO.

🔐 Simulação de Ataques de Força Bruta com Kali Linux e Medusa
📌 Sobre o Projeto

Este projeto foi desenvolvido como parte de um desafio prático da DIO, com o objetivo de aplicar conhecimentos de segurança da informação por meio da simulação de ataques de força bruta (Brute Force) e Password Spraying.

Os testes foram realizados em um ambiente controlado, utilizando máquinas virtuais e aplicações intencionalmente vulneráveis, com o auxílio do Kali Linux e da ferramenta Medusa.

🛠️ Ferramentas e Tecnologias
Kali Linux
Medusa
Metasploitable 2
DVWA (Damn Vulnerable Web Application)
Oracle VirtualBox
Nmap
🖥️ Configuração do Ambiente
Instalação do Oracle VirtualBox.
Criação de duas máquinas virtuais: Kali Linux e Metasploitable 2.
Configuração da rede virtual no modo Host-Only.
Inicialização das máquinas virtuais.
Verificação da comunicação entre as máquinas.
Identificação dos serviços disponíveis na máquina alvo utilizando o Nmap.

🧪 Cenários de Teste

1. Força Bruta em FTP

Objetivo: simular tentativas automatizadas de autenticação no serviço FTP.

Passos realizados:

Identificação do serviço FTP na máquina Metasploitable 2.
Verificação da disponibilidade da porta do serviço.
Criação de uma wordlist com usuários e senhas para teste.
Utilização do Medusa para realizar as tentativas de autenticação com o módulo ftp.
Análise dos resultados apresentados pela ferramenta.
Validação das credenciais identificadas.


2. Ataque de Força Bruta no DVWA

Objetivo: simular tentativas automatizadas de autenticação em um formulário web.

Passos realizados:

Inicialização e configuração do DVWA.
Acesso à aplicação por meio do navegador no Kali Linux.
Configuração do nível de segurança da aplicação para o teste.
Preparação das wordlists de usuários e senhas.
Utilização do Medusa para realizar as tentativas de autenticação com o módulo web-form.
Análise das respostas retornadas pela aplicação.
Validação dos resultados obtidos.


3. Password Spraying em SMB

Objetivo: simular um ataque de Password Spraying utilizando o Meduse e o Enum4Linux.

Passos realizados:

Identificação do serviço SMB na máquina Metasploitable 2.
Verificação das informações disponibilizadas pelo serviço.
Enumeração de usuários existentes no ambiente.
Criação de uma lista de usuários e uma wordlist de senhas.
Utilização do Medusa para simular tentativas de autenticação com o módulo smbnt.
Análise dos resultados apresentados.
Validação das credenciais identificadas.

🛡️ Medidas de Prevenção

Durante os experimentos, foi possível observar a importância de implementar mecanismos de proteção contra ataques de força bruta.

Principais medidas de prevenção:

Utilização de senhas fortes e exclusivas.
Implementação de autenticação multifator (MFA).
Limitação de tentativas de autenticação.
Monitoramento de logs de acesso.
Bloqueio de contas após tentativas suspeitas, com políticas adequadas.
Restrição de acesso aos serviços por meio de firewall.
Desativação de serviços desnecessários.
Atualização constante dos sistemas e aplicações.

📸 Evidências

As capturas de tela dos procedimentos realizados e dos resultados obtidos estão disponíveis no diretório:

/imagens

📚 Referências
Kali Linux
Medusa
Metasploitable 2
DVWA
Nmap

⚠️ Aviso

Todos os testes foram realizados em ambiente virtual controlado, com finalidade exclusivamente educacional. As técnicas apresentadas devem ser utilizadas somente em sistemas próprios ou com autorização explícita.

📝 Conclusão

A realização deste projeto permitiu colocar em prática conceitos de segurança da informação, compreender o funcionamento dos ataques de força bruta e Password Spraying e 
utilizar o Kali Linux e o Medusa em diferentes cenários de auditoria.

Além disso, foi possível compreender a importância de implementar medidas preventivas para proteger serviços e aplicações contra tentativas de acesso não autorizado.

