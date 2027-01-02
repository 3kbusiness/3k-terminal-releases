<p align="center"><img src="docs/imagens/simbolo.png" width="96" alt="Símbolo do 3K Terminal"></p>

<h1 align="center">3K Terminal</h1>

<p align="center">
  Os terminais do seu computador no celular, em outro computador ou no navegador, ao vivo.<br>
  Acompanhe e responda agentes de IA, como o Claude Code, de onde você estiver.
</p>

<p align="center">
  <a href="#baixar"><b>Baixar</b></a> ·
  <a href="#como-começar"><b>Como começar</b></a> ·
  <a href="#guias"><b>Guias</b></a> ·
  <a href="#não-conecta"><b>Não conecta?</b></a> ·
  <a href="https://github.com/3kbusiness/3k-terminal-releases/releases"><b>Novidades</b></a>
</p>

<p align="center">
  <img src="docs/imagens/inicio.jpg" width="24%" alt="Espaços e agentes do servidor no iPhone">
  <img src="docs/imagens/chat.jpg" width="24%" alt="Conversa com o Claude Code no iPhone">
  <img src="docs/imagens/terminal.jpg" width="24%" alt="Terminal ao vivo no iPhone">
  <img src="docs/imagens/revisao.jpg" width="24%" alt="Revisão das alterações do Git no iPhone">
</p>

## Baixar

### No computador que tem os terminais

| Sistema | Instalador | Observação |
|---|---|---|
| **Windows** (64 bits) | [**3K-Terminal-Setup.exe**](https://github.com/3kbusiness/3k-terminal-releases/releases/latest/download/3K-Terminal-Setup.exe) | Atualiza sozinho |
| **macOS** 12 ou mais novo | [Arquivo `.pkg` da versão 1.0.1](https://github.com/3kbusiness/3k-terminal-releases/releases/download/v1.0.1/3K-Terminal-1.0.1-macOS.pkg) | App e acesso aos terminais do Mac |
| **Ubuntu e Debian** (64 bits) | [Arquivo `.deb` da versão 1.0.1](https://github.com/3kbusiness/3k-terminal-releases/releases/download/v1.0.1/3K-Terminal-1.0.1-linux-amd64.deb) | App e acesso aos terminais do computador |
| **Fedora e openSUSE** (64 bits) | [Arquivo `.rpm` da versão 1.0.1](https://github.com/3kbusiness/3k-terminal-releases/releases/download/v1.0.1/3K-Terminal-1.0.1-linux-x86_64.rpm) | App e acesso aos terminais do computador |

### No aparelho que vai acessar

| Aparelho | Onde baixar |
|---|---|
| **iPhone e iPad** (iOS 15 ou mais novo) | [App Store](https://apps.apple.com/br/app/3k-terminal/id6823224702) (Brasil) |
| **Android** | [Arquivo `.apk` da versão 1.0.1](https://github.com/3kbusiness/3k-terminal-releases/releases/download/v1.0.1/3K-Terminal-1.0.1-android.apk) |
| **Outro computador** | O mesmo instalador da tabela de cima |
| **Navegador** | Nada a instalar: [veja como abrir](docs/conectar.md#pelo-navegador) |

### O sistema bloqueou o instalador?

Os instaladores ainda não têm assinatura digital, e por isso o sistema avisa na primeira vez:

- **Windows:** clique em **Mais informações** → **Executar assim mesmo**.
- **macOS:** abra **Ajustes do Sistema → Privacidade e Segurança** e clique em **Abrir Mesmo Assim**.
- **Android:** permita a instalação de apps para o navegador que baixou o arquivo.

O passo a passo de cada sistema está em [Instalar](docs/instalar.md).

## Como começar

1. **Instale o [Tailscale](https://tailscale.com/download) nos dois aparelhos** e entre com a mesma conta. É ele que liga um ao outro com segurança, sem abrir portas no roteador.
2. **Instale o 3K Terminal no computador** que tem os terminais e abra o app.
3. **Escolha "Este computador é o servidor".** Aparece um QR code.
4. **No celular**, abra o 3K Terminal, toque em **Ler o QR code** e aponte para a tela do computador.

Pronto: os terminais do computador aparecem no aparelho. O passo a passo completo está em [Conectar um aparelho](docs/conectar.md).

> **Só quer conhecer?** Abra o app e toque em **Ver demonstração**. Ele mostra um servidor de exemplo, sem precisar de computador nem do Tailscale.

## O que dá para fazer

- **Terminais ao vivo**, organizados em espaços e tabs, com histórico e divisão de tela. Fechar o app não fecha os terminais.
- **Ver quem precisa de você.** O app mostra qual agente está trabalhando, qual terminou e qual espera uma resposta, e avisa no celular.
- **Conversar com o Claude Code, o Codex e o OpenCode** num chat: perguntas viram botões, e dá para mandar fotos, arquivos e áudio.
- **Criar os seus agentes**, com o seu comando, e trocar o modelo do Codex e do OpenCode pelo chat.
- **Deixar do seu jeito**: cores, o que aparece na caixa de mensagem e botões seus, pelas telas ou num arquivo de configuração só.
- **Revisar o que mudou** nos repositórios Git, linha a linha.
- **Acompanhar o consumo** das contas do Claude.

## Não conecta?

1. O computador está ligado, e não suspenso?
2. O Tailscale está ligado **nos dois aparelhos**, com a **mesma conta**?
3. O código tem menos de 10 minutos? Se passou, gere outro.
4. Ainda não? No Windows, use menu Iniciar → **Reparar o 3K Terminal**. No Mac e no Linux, rode `3k-terminais reparar`. O reparo não apaga nada.

Mais casos em [Resolver problemas](docs/problemas.md).

## Segurança

- Só entra quem está na sua rede do Tailscale **e** foi pareado com um código gerado no computador.
- O app fala direto com o seu computador. Não há cadastro, e os terminais não passam por servidores nossos.
- Perdeu o celular? Tire o acesso em **Aparelhos pareados** → **Revogar**. Ele cai na hora.

Detalhes, inclusive o que os avisos do iPhone enviam, em [Segurança e privacidade](docs/seguranca-e-privacidade.md).

## Guias

| Guia | Para quê |
|---|---|
| [Instalar](docs/instalar.md) | Windows, macOS, Linux, iPhone e Android, com os avisos de cada sistema |
| [Conectar um aparelho](docs/conectar.md) | Parear por QR code, link ou código, usar no navegador e tirar um aparelho |
| [Usar no dia a dia](docs/usar.md) | Espaços, chat, avisos, revisão, áudio e atalhos de teclado |
| [Resolver problemas](docs/problemas.md) | Não conecta, instalador bloqueado, reparo e diagnóstico |
| [Atualizar e desinstalar](docs/atualizar-e-desinstalar.md) | Versões novas, onde ficam os dados e como remover |
| [Segurança e privacidade](docs/seguranca-e-privacidade.md) | Quem consegue entrar e por onde os dados passam |

## Ajuda

- Comece por [Resolver problemas](docs/problemas.md).
- Não resolveu? Fale com a gente pela [página de suporte](https://3kbusiness.com.br/3k-terminal.html) ou [abra uma issue](https://github.com/3kbusiness/3k-terminal-releases/issues). As issues são públicas: não publique códigos de pareamento, senhas nem o arquivo de diagnóstico.

Este repositório reúne os instaladores e a documentação. O código do 3K Terminal não fica aqui.

O 3K Terminal é um produto da [3K Business](https://3kbusiness.com.br).
