# estudos-preliminares-kali
Estudo sobre ataques de força bruta em ambiente controlado e medidas de mitigação.
Estudo de Ataques de Força Bruta com Kali Linux e Medusa

Aviso ético: Todo o conteúdo deste repositório tem fins exclusivamente educacionais e refere-se a estudos voltados para ambiente de laboratório controlado e autorizado.

Sobre o Projeto
Este repositório foi criado para documentar meu aprendizado prático e teórico sobre ataques de senha utilizando o Kali Linux e a ferramenta Medusa. O objetivo é entender como funcionam testes de força bruta em diferentes serviços, como FTP, formulários web e SMB, em um ambiente controlado e, principalmente, aprender como proteger sistemas reais contra esse tipo de ameaça.

1. Fundamentos de Ataques de Senha
Com base nas aulas Principais Tipos de Ataques e Password Spraying e Credential Stuffing:

Força bruta e dicionário: É um ataque baseado em tentativa e erro automatizada. Na força bruta comum, a ferramenta testa várias combinações de caracteres até achar a senha certa, o que pode demorar bastante. Já no ataque de dicionário, a gente usa uma lista pronta, conhecida como wordlist, com palavras reais, senhas comuns e padrões conhecidos para acelerar a descoberta.

Password spraying: Diferente da força bruta comum, que tenta várias senhas em um único usuário, aqui a lógica se inverte. Testamos uma mesma senha comum em várias contas diferentes ao mesmo tempo. Isso ajuda a evitar o bloqueio de contas, o account lockout, porque cada usuário recebe apenas uma ou poucas tentativas erradas, ficando abaixo do limite de segurança do sistema.

Credential stuffing: Acontece quando alguém pega pares de usuário ou e-mail e senha que já foram vazados em outros sites ou serviços e testa essas mesmas credenciais em massa em outras plataformas, apostando que muita gente reutiliza a mesma senha em vários lugares.

2. Ferramentas Estudadas no Kali Linux
Resumo das ferramentas apresentadas no módulo:

| Ferramenta | Foco e uso principal | Quando escolher |
| Hydra | Força bruta online rápida contra vários protocolos de rede como SSH, FTP, HTTP, SMB e RDP | Quando precisar testar serviços de rede ou formulários web de forma rápida e paralela |
| Ncrack | Quebra de autenticação online focada em estabilidade, feita pelo pessoal do Nmap | Quando já estiver usando o Nmap e quiser importar resultados ou testar serviços como RDP e SSH sem travar o alvo |
| John the Ripper | Quebra de senhas offline a partir de hashes ou arquivos protegidos | Quando você já tiver obtido o hash ou arquivo protegido e quiser quebrar localmente sem gerar tráfego na rede |
| WPScan | Scanner focado em vulnerabilidades do WordPress, como usuários, plugins e temas | Quando o alvo for um site em WordPress e você precisar enumerar usuários e testar senhas no login |
| Patator | Força bruta modular em Python com bastante controle sobre as requisições | Quando o Hydra falhar, gerar falsos positivos ou quando precisar ajustar detalhes específicos do ataque |
| Medusa | Força bruta online modular e paralelizada por threads | Como uma ótima alternativa ao Hydra para testar vários hosts em paralelo, principalmente em FTP, SSH e SMB |

3. Arquitetura Planejada do Laboratório
Com base em Ambiente com Kali Linux e Metasploitable 2 e Alcançando a Máquina Vulnerável no Metasploitable 2:

Virtualizador: VirtualBox em rede isolada host-only
Máquina de auditoria: Kali Linux
Alvo vulnerável: Metasploitable 2, incluindo o DVWA
Como descobrir e validar a conexão com o alvo: Primeiro verificamos se as máquinas se enxergam usando o comando ping e conferimos os IPs. Depois, usamos o Nmap para confirmar se a máquina alvo está acessível na rede e listar quais portas e serviços estão abertos, como a porta 21 do FTP, a 80 do HTTP e DVWA e a 445 do SMB.

4. Wordlists e Cenários de Teste Estudados
Com base em Criando Arquivos de Usuários e Senhas Comuns, Criação de Wordlists, Ataques de Força Bruta em Formulários de Login Web e Utilizando o Medusa para Simular Combinações de Acesso:

Criação de wordlists: Aprendi que nem sempre a melhor ideia é começar com listas gigantescas que demoram horas e geram muito barulho na rede. O ideal é montar listas menores e focadas no contexto do alvo, como as que salvei em wordlist/usuarios.txt e wordlist/passwords.txt, misturando nomes prováveis e senhas comuns antes de partir para listas enormes como a rockyou.txt.

Cenário FTP: No FTP, porta 21, o Medusa usa o módulo ftp para enviar combinações de usuário e senha direto para o serviço. Como é um protocolo padronizado, a própria resposta do servidor já diz de forma clara se o login deu certo ou errado.

Cenário Web com DVWA: Em um formulário web, a autenticação acontece via requisições HTTP, GET ou POST, e não em um protocolo fixo como o FTP. Por isso, é preciso olhar a estrutura da página, como a URL de login, os campos do formulário e os cookies de sessão como o PHPSESSID no DVWA, além de definir uma mensagem de erro ou sucesso na resposta HTML para o Medusa saber quando acertou a senha.

5. Ataque em Cadeia: SMB e Cenário Corporativo
Com base em Ataque em Cadeia: Enumeração SMB e Password Spraying, Simulando um Cenário Corporativo Mal Configurado, Criando uma Lista de Usuários e Testando o Acesso Utilizando Smbclient:

1. Enumeração de usuários no SMB: Vem antes do ataque de senha porque, se a gente já souber quais usuários realmente existem no sistema, não perdemos tempo chutando nomes aleatórios e conseguimos focar o ataque em contas reais.
2. Lista de usuários com password spraying: Em um ambiente corporativo mal configurado, com senhas fracas ou padrão, ausência de bloqueio adequado ou sem autenticação em dois fatores, juntar uma lista de usuários válidos com o password spraying facilita muito conseguir pelo menos um acesso válido sem disparar alertas de bloqueio.
3. Validação com smbclient: Depois que a ferramenta aponta uma possível combinação de usuário e senha, usamos o smbclient para conectar de verdade no compartilhamento SMB e confirmar se o acesso funciona mesmo, além de ver quais pastas ou arquivos ficam expostos.

6. Limitações do Medusa e Aprendizados
Com base na aula Limitações do Medusa e Dicas Finais:

Limitações que chamaram atenção: Pode ser mais chato de configurar em formulários web modernos, que usam tokens CSRF, JavaScript pesado ou CAPTCHA. Em redes com bloqueio de tentativas ou limite de requisições, ele pode acabar bloqueando contas ou gerando falsos positivos se rodar com muitas threads. Além disso, ele não faz quebra de senhas offline, pois para isso ferramentas como John the Ripper ou Hashcat são as indicadas.

Reflexão: O que ficou mais claro para mim nesse módulo é que ataques de força bruta raramente dependem só de força bruta de verdade. Quando a gente entende o serviço, enumera usuários primeiro e monta uma wordlist bem pensada, o teste fica muito mais eficiente. Isso mostra na prática por que senhas simples e serviços mal configurados são um risco tão grande.

7. Medidas de Mitigação
Para cada cenário estudado, como proteger o ambiente na vida real:

FTP: Desativar o serviço se ele não for realmente necessário. Se precisar transferir arquivos, trocar por alternativas seguras e criptografadas, como SFTP ou FTPS, desabilitar login anônimo e exigir senhas fortes.

Formulário Web: Implementar limitação de tentativas, bloqueio temporário de conta ou IP com ferramentas como o fail2ban, uso de CAPTCHA após falhas seguidas e ativar autenticação em dois fatores.

SMB: Aplicar o princípio do menor privilégio nas pastas compartilhadas, restringir a enumeração anônima de usuários, manter o sistema atualizado, usar senhas fortes e segmentar a rede para não expor o SMB diretamente.
