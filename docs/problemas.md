# Resolver problemas

[Início](../README.md) · [Instalar](instalar.md) · [Conectar](conectar.md) · [Usar](usar.md) · **Problemas** · [Atualizar](atualizar-e-desinstalar.md) · [Segurança](seguranca-e-privacidade.md)

- [O aparelho não conecta](#o-aparelho-não-conecta)
- [O código não funciona](#o-código-não-funciona)
- [O sistema bloqueou o instalador](#o-sistema-bloqueou-o-instalador)
- [O endereço não abre no navegador](#o-endereço-não-abre-no-navegador)
- [Os avisos não chegam](#os-avisos-não-chegam)
- [Reparar](#reparar)
- [Pedir ajuda](#pedir-ajuda)

## O aparelho não conecta

Confira nesta ordem:

1. **O computador está ligado?** Suspenso ou desligado, ele não responde.
2. **O Tailscale está ligado nos dois**, com a mesma conta? No celular, outra VPN ativa costuma desligar o Tailscale.
3. **O computador foi preparado para ser acessado?** Abra o app nele e veja se está como servidor: em **Adicionar servidor**, a opção de usar este computador só aparece se ele ainda não for um. Se você instalou só o app, instale o completo (no Windows, **App e terminais**; no Mac, o arquivo `.pkg`).
4. **Está tudo no ar?** No Windows: menu Iniciar → **Status do agente**. No Mac e no Linux: `3k-terminais status`.
5. Se algo aparecer com problema, use o [reparo](#reparar).

Se o app mostrar **Pareie de novo**, o acesso daquele aparelho foi tirado: [pareie outra vez](conectar.md).

## O código não funciona

O código vale por 10 minutos e serve para um aparelho só. Gere outro no computador e use logo em seguida.

## O sistema bloqueou o instalador

Os instaladores ainda não têm assinatura digital, e por isso o sistema avisa. Baixe sempre [desta página](https://github.com/3kbusiness/3k-terminal-releases/releases).

- **Windows:** **Mais informações** → **Executar assim mesmo**. Se o **Controle Inteligente de Aplicativos** estiver ligado, ele não oferece essa opção e bloqueia a instalação.
- **macOS:** **Ajustes do Sistema → Privacidade e Segurança** → **Abrir Mesmo Assim**.
- **Android:** permita a instalação de apps para o navegador que baixou o arquivo.

## O endereço não abre no navegador

- O aparelho em que você abre o navegador também precisa do Tailscale ligado.
- Confira o final do endereço: `:17420`.
- Aviso de certificado ou microfone indisponível: ligue **MagicDNS** e **HTTPS Certificates** em [DNS, no painel do Tailscale](https://login.tailscale.com/admin/dns). No Linux, rode também `sudo tailscale set --operator=$USER`.

## Os avisos não chegam

- Confira a permissão de notificações do 3K Terminal nos ajustes do celular.
- Em **Configurações → Avisos**, veja se o tipo de aviso está ligado. De fábrica, o celular só avisa sobre os agentes que você acionou por ele.
- O agente está aberto na sua tela? Então ele não gera aviso.

## Reparar

O reparo confere e conserta a instalação, sem perder espaços, terminais nem aparelhos pareados.

- **Windows:** menu Iniciar → **Reparar o 3K Terminal**.
- **macOS e Linux:** `3k-terminais reparar`.
- **Pelo app:** **Configurações → Diagnóstico e reparo**.

## Pedir ajuda

Gere o diagnóstico: um arquivo `.zip` com os registros do programa, sem conversas, telas nem senhas.

- **Windows:** menu Iniciar → **Gerar diagnóstico**.
- **macOS e Linux:** `3k-terminais diagnostico`.

Mande o arquivo pela [página de suporte](https://3kbusiness.com.br/3k-terminal.html), com a versão do 3K Terminal, o sistema dos dois aparelhos e o que aconteceu. Ele pode conter nomes de pastas: não anexe em [issues](https://github.com/3kbusiness/3k-terminal-releases/issues), que são públicas.
