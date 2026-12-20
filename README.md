# 🔐 Simulando Malware em Python — Ransomware e Keylogger

Projeto de estudo desenvolvido como parte do desafio da trilha de Cibersegurança da [DIO](https://www.dio.me/), com o objetivo de compreender e documentar o funcionamento de dois tipos de malware: Ransomware e Keylogger.

O material utiliza exemplos didáticos em Python para demonstrar conceitos como criptografia de arquivos, captura de eventos de teclado, armazenamento de informações e exfiltração de dados por e-mail.

> ⚠️ **Aviso legal e ético**
>
> Este projeto possui finalidade exclusivamente educacional. Os códigos analisados foram disponibilizados pelo curso e devem ser utilizados somente em ambientes controlados, com arquivos e dados de teste. Não utilize mecanismos de captura de teclado ou criptografia não autorizada contra dispositivos de terceiros.

---

## 📋 Sumário

- [Objetivo](#-objetivo)
- [Ferramentas Utilizadas](#-ferramentas-utilizadas)
- [Cenário 1 — Ransomware](#-cenário-1--ransomware)
- [Cenário 2 — Descriptografia](#-cenário-2--descriptografia)
- [Cenário 3 — Keylogger](#-cenário-3--keylogger)
- [Cenário 4 — Exfiltração de Dados](#-cenário-4--exfiltração-de-dados)
- [Análise de Segurança](#-análise-de-segurança)
- [Recomendações de Mitigação](#-recomendações-de-mitigação)
- [Aprendizados](#-aprendizados)
- [Referências](#-referências)
- [Estrutura do Repositório](#-estrutura-do-repositório)

---

## 🎯 Objetivo

Compreender como funcionam duas categorias de malware utilizando exemplos em Python:

- **Ransomware:** mecanismo de criptografia de arquivos e indisponibilidade de informações.
- **Keylogger:** captura de eventos de teclado e armazenamento de informações digitadas.

Além da compreensão técnica, o estudo busca identificar os riscos associados a essas ameaças e conhecer mecanismos de prevenção, detecção e mitigação.

## 🛠️ Ferramentas Utilizadas

- **Python 3** — linguagem utilizada nos exemplos.
- **Cryptography (Fernet)** — biblioteca para criptografia simétrica.
- **Pynput** — biblioteca para monitoramento de eventos de teclado.
- **OS** — manipulação de arquivos e diretórios.
- **Smtplib** — comunicação com servidores SMTP.
- **Threading** — execução de tarefas programadas.
- **Git e GitHub** — versionamento e documentação.

---

## 🔒 Cenário 1 — Ransomware

### 1.1 Conceito

Ransomware é um tipo de malware que restringe o acesso aos dados de uma vítima, geralmente utilizando criptografia para tornar os arquivos inacessíveis.

Em ataques reais, os responsáveis costumam exigir um pagamento para supostamente fornecer os meios de recuperação.

### 1.2 Geração da chave criptográfica

O exemplo utiliza a biblioteca `cryptography`, especificamente a implementação Fernet.

A chave é gerada e armazenada em um arquivo chamado `chave.key`.

```python
key = Fernet.generate_key()

with open('chave.key', 'wb') as key_file:
    key_file.write(key)
```

A Fernet utiliza criptografia simétrica autenticada. Isso significa que a mesma chave é necessária para criptografar e descriptografar os dados.

### 1.3 Identificação e criptografia dos arquivos

O script utiliza `os.walk()` para percorrer os diretórios e localizar os arquivos que serão utilizados no experimento.

O conteúdo é lido em modo binário e submetido à operação de criptografia.

```python
with open(file_path, 'rb') as file:
    file_data = file.read()

encrypted_data = f.encrypt(file_data)
```

Posteriormente, o conteúdo criptografado é gravado no arquivo correspondente.

**Resultado esperado:** os arquivos de teste deixam de apresentar seu conteúdo original e passam a armazenar dados criptografados.

### 1.4 Mensagem de resgate

O exemplo também utiliza um arquivo de texto chamado `LEIA ISSO.txt`, simulando a mensagem que normalmente acompanha um ataque de ransomware.

Essa etapa demonstra como os atacantes comunicam à vítima que seus arquivos foram comprometidos e apresentam uma exigência de pagamento.

---

## 🔓 Cenário 2 — Descriptografia

### 2.1 Recuperação dos arquivos

O segundo script demonstra o processo inverso.

A chave armazenada anteriormente é carregada e utilizada para recuperar o conteúdo original dos arquivos.

```python
with open('chave.key', 'rb') as key_file:
    key = key_file.read()

f = Fernet(key)
```

Após carregar a chave, o conteúdo criptografado pode ser submetido à operação de descriptografia.

```python
decrypted_data = f.decrypt(file_data)
```

### 2.2 Importância do gerenciamento de chaves

Um ponto importante observado na implementação é a dependência da chave criptográfica para recuperar os dados.

A perda da chave pode tornar a recuperação inviável, especialmente quando não existem cópias de segurança.

Também é importante observar que a geração de uma nova chave a cada execução pode comprometer a recuperação de arquivos anteriormente criptografados caso a chave original seja sobrescrita.

Isso demonstra por que o gerenciamento seguro de chaves é um componente fundamental em qualquer sistema criptográfico.

---

## ⌨️ Cenário 3 — Keylogger

### 3.1 Conceito

Keylogger é uma ferramenta capaz de registrar as teclas pressionadas durante a utilização de um dispositivo.

Quando utilizado de maneira maliciosa, pode capturar informações sensíveis, incluindo senhas, mensagens e dados pessoais.

### 3.2 Captura de eventos de teclado

O exemplo utiliza a biblioteca `pynput`, especificamente o módulo `keyboard`, para monitorar eventos gerados pelo teclado.

O mecanismo utiliza um Listener para identificar as teclas pressionadas.

```python
from pynput import keyboard

def on_press(key):
    # Tratamento do evento capturado
    pass

with keyboard.Listener(on_press=on_press) as listener:
    listener.join()
```

A implementação também demonstra o tratamento de diferentes tipos de eventos:

- Caracteres convencionais;
- Espaços;
- Enter;
- Tab;
- Backspace;
- Teclas especiais.

### 3.3 Armazenamento das informações

Os eventos capturados são organizados e armazenados em um arquivo chamado `log.txt`.

Esse comportamento demonstra como informações digitadas pelo usuário podem ser registradas sem que exista uma interação direta com os campos de texto das aplicações.

### 3.4 Execução sem janela de console

O material apresenta uma versão com extensão `.pyw`.

No Windows, essa extensão permite executar scripts Python sem abrir a janela tradicional do console.

Esse recurso demonstra como determinadas aplicações podem funcionar sem uma interface visível, embora isso não signifique que sejam indetectáveis pelo sistema operacional ou por ferramentas de segurança.

---

## 📡 Cenário 4 — Exfiltração de Dados

### 4.1 Conceito

Exfiltração de dados é o processo de transferência não autorizada de informações de um ambiente comprometido para um destino externo.

No contexto de um keylogger, os registros capturados podem representar informações de interesse para um atacante.

### 4.2 Comunicação por e-mail

O segundo exemplo de keylogger apresenta a utilização da biblioteca `smtplib`, responsável pela comunicação com servidores SMTP.

O objetivo didático é demonstrar como informações armazenadas localmente podem ser transmitidas por um serviço de e-mail.

### 4.3 Execução periódica

O código também utiliza `threading.Timer` para programar tarefas periódicas.

Esse conceito permite compreender como determinadas atividades podem ser executadas em intervalos definidos, sem depender de uma interação manual a cada execução.

**Observação:** a implementação apresenta limitações no tratamento de teclas especiais e na organização dos eventos capturados. Portanto, deve ser entendida como uma demonstração introdutória, não como uma implementação completa.

---

## 🔎 Análise de Segurança

Os exemplos permitem relacionar as ameaças estudadas aos três pilares da segurança da informação.

| Pilar | Relação com os malwares |
|---|---|
| Confidencialidade | O keylogger pode expor informações privadas. |
| Integridade | A alteração não autorizada de arquivos compromete sua integridade. |
| Disponibilidade | O ransomware pode impedir o acesso aos dados. |

### Indicadores de comprometimento (IoCs)

Alguns comportamentos podem indicar atividades suspeitas:

**Possíveis indicadores de ransomware:**

- Alteração repentina de diversos arquivos.
- Atividade incomum de leitura e escrita no disco.
- Criação de mensagens de resgate.
- Processos realizando operações de criptografia em grande quantidade de arquivos.

**Possíveis indicadores de keylogger:**

- Processos desconhecidos monitorando eventos de teclado.
- Aplicações com permissões incompatíveis com sua finalidade.
- Criação de arquivos de log desconhecidos.
- Comunicação de rede inesperada.
- Transferência de informações por serviços de e-mail sem justificativa.

Esses indicadores devem ser analisados em conjunto, pois isoladamente não comprovam a existência de um malware.

---

## 🛡️ Recomendações de Mitigação

- **Antivírus e EDR:** utilizar soluções capazes de identificar comportamentos suspeitos, monitorar processos e responder a possíveis incidentes.
- **Firewall:** controlar conexões de entrada e saída, restringindo comunicações não autorizadas.
- **Backups:** manter cópias de segurança atualizadas e isoladas do ambiente principal, permitindo recuperar informações após incidentes.
- **Princípio do menor privilégio:** conceder aos usuários e aplicações somente as permissões necessárias.
- **Sandboxing:** executar e analisar arquivos suspeitos em ambientes isolados, como máquinas virtuais.
- **Monitoramento de processos:** investigar aplicações desconhecidas e atividades incompatíveis com o funcionamento esperado do sistema.
- **Conscientização:** evitar arquivos de procedência desconhecida, links suspeitos e solicitações inesperadas de credenciais.
- **Autenticação multifator:** adicionar uma camada adicional de proteção às contas e serviços.

---

## 📚 Aprendizados

- Diferença entre criptografia simétrica e o processo de recuperação dos dados utilizando a mesma chave.
- Como a biblioteca Fernet pode ser utilizada para proteger arquivos.
- A importância do gerenciamento e armazenamento seguro de chaves criptográficas.
- Como eventos de teclado podem ser monitorados utilizando bibliotecas Python.
- Diferença entre captura local de informações e exfiltração de dados.
- Como protocolos de comunicação, como SMTP, podem ser utilizados para transferir informações.
- Como atividades aparentemente simples podem representar riscos à confidencialidade, integridade e disponibilidade.
- A importância de identificar comportamentos suspeitos e implementar mecanismos de prevenção e resposta.

---

## 📎 Referências

- [Python — Documentação Oficial](https://docs.python.org/3/)
- [Cryptography — Documentação Oficial](https://cryptography.io/)
- [Pynput — Biblioteca Python](https://pypi.org/project/pynput/)
- [Smtplib — Documentação Oficial](https://docs.python.org/3/library/smtplib.html)
- [GitHub — Documentação](https://docs.github.com/)
- Material didático: *Simulando um Malware de Captura de Dados Simples em Python e Aprendendo a se Proteger* — DIO.

---

*Projeto desenvolvido para fins exclusivamente educacionais, como parte da trilha de Cibersegurança da [Digital Innovation One (DIO)](https://www.dio.me/).* 
