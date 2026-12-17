# investigacao-phishing-soc
Investigação prática de Phishing (SOC Nível 1): análise de cabeçalhos de e-mail (SPF/DKIM/DMARC), coleta de IoCs com MXToolbox e VirusTotal e resposta a incidentes.

Estudo de caso prático de Segurança Defensiva (Blue Team / SOC) focado na triagem, análise forense de cabeçalhos de e-mail (Email Header Analysis), coleta de Indicadores de Comprometimento (IoCs) e resposta a incidentes envolvendo tentativas de Credential Harvesting (roubo de credenciais).

📋 Cenário do Incidente

Um colaborador do departamento financeiro reportou à equipe de SOC o recebimento de uma mensagem suspeita solicitando a redefinição urgente de senha corporativa (Microsoft 365) sob ameaça de bloqueio da conta em 2 horas.
• Assunto: [URGENTE] Bloqueio de conta em 2 horas - Ação Necessária
• Remetente Aparente (From): "Suporte TI - TechCorp" <suporte@techcorpbrasil.com.br>
• Endereço de Resposta (Reply-To): atualizacao-cadastro@mail-alert-security.xyz
• URL Maliciosa (Defanged): hxxp://login-microsoft365-verificacaomail-alert-securityxyz/auth

🛠️ Ferramentas Utilizadas

• MXToolbox (Email Header Analyzer): Inspeção da rota de entrega, validação de registros de autenticação (SPF, DKIM, DMARC) e verificação em listas de bloqueio (Blacklists).
• VirusTotal: Enriquecimento de inteligência de ameaças (Threat Intelligence), análise de reputação de IP e identificação de infraestrutura anônima.
• Técnicas Aplicadas: Defanging de URLs/IPs para manuseio seguro de artefatos e identificação de táticas de Engenharia Social.

🔎 Análise Técnica e Achados (IoCs)


1. Análise de Cabeçalho e Autenticação (MXToolbox)

Ao inspecionar o cabeçalho bruto do e-mail, foram identificadas múltiplas anomalias críticas:
• Falsificação de Remetente (Email Spoofing): Embora o campo From exiba o domínio legítimo da empresa, o servidor de origem real (Received) é mail-alert-security.xyz (185.220.101.4) e o campo Reply-To redireciona respostas para esse domínio externo.
• Falha nos Protocolos de Autenticação:
	• SPF: fail (O IP 185.220.101.4 não está autorizado a enviar e-mails pelo domínio techcorpbrasil.com.br).
	• DKIM: none (Ausência de assinatura criptográfica válida).
	• DMARC: fail (Falha na política de alinhamento de domínio).
• Blacklist: O servidor de origem consta ativo em listas internacionais de bloqueio.

<img width="886" height="767" alt="image" src="https://github.com/user-attachments/assets/5f21cbaa-e02d-442a-9671-c111514753be" />

2. Inteligência de Ameaças e Reputação (VirusTotal)

A consulta passiva do endereço IP remetente revelou:
• Detecção: 13/92 fornecedores de segurança classificaram o IP 185.220.101.4 como malicioso.
• Infraestrutura e Origem: Hospedado na Alemanha (DE - AS 60729) com identificação ativa de nó de saída da rede Tor (tor), indicando tentativa deliberada de anonimização da origem do ataque.

<img width="886" height="116" alt="image" src="https://github.com/user-attachments/assets/e142ccc2-dd07-4139-9fde-ae15eab1192f" />

🛡️ Contenção e Recomendações de Mitigação

1. Orientação ao Usuário: Confirmado como Verdadeiro Positivo (Phishing). Orientar o colaborador a não clicar no link, não responder à mensagem e excluir o e-mail.
2. Bloqueio Perimetral (Firewall / Proxy / SEG):
	• Bloquear o domínio mail-alert-security.xyz e a URL login-microsoft365-verificacaomail-alert-securityxyz no filtro web/proxy corporativo.
	• Adicionar o IP 185.220.101.4 à lista de bloqueio do gateway de e-mail (SEG).
3. Varredura Preventiva (Threat Hunting): Pesquisar nos logs do servidor de e-mail se outros colaboradores receberam mensagens do mesmo remetente ou IP e remover das caixas de entrada.
4. Hardening de E-mail: Revisar a política de DMARC do domínio corporativo para p=reject, garantindo que e-mails que falhem na autenticação sejam rejeitados automaticamente antes de chegar aos usuários.
