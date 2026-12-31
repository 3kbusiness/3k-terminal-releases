# Segurança e privacidade

[Início](../README.md) · [Instalar](instalar.md) · [Conectar](conectar.md) · [Usar](usar.md) · [Problemas](problemas.md) · [Atualizar](atualizar-e-desinstalar.md) · **Segurança**

O 3K Terminal dá acesso aos terminais do seu computador. Quem entra pode fazer nele o que você faria.

## Quem consegue entrar

Um aparelho só entra se passar pelas duas condições:

1. **Estar na sua rede do Tailscale**, com a sua conta ou com a de alguém que você liberou.
2. **Ter sido pareado** com um código gerado no computador, que vale 10 minutos e serve uma vez.

O computador não fica aberto na internet, e não é preciso mexer no roteador.

## Por onde passam os dados

O app fala direto com o seu computador, pela rede privada do Tailscale, com criptografia. Não há cadastro no 3K Terminal, e os terminais e as conversas não passam por servidores nossos.

Alguns recursos dependem de outros serviços:

| Recurso | O que sai do computador |
|---|---|
| **Avisos do iPhone com o app fechado** | O texto do aviso (o espaço, a tab e, se houver, a pergunta do agente) passa pelo servidor de avisos da 3K e pela Apple |
| **Transcrição com OpenAI ou Groq** | O áudio vai ao serviço que você escolheu |
| **Telegram e WhatsApp** | As conversas dos agentes vão aos grupos que você ligar |

Os avisos se desligam em **Configurações → Avisos**. Transcrição, Telegram e WhatsApp só funcionam depois que você liga. Os agentes de IA que você usa seguem as regras de cada fornecedor.

Leia também a [política de privacidade](https://3kbusiness.com.br/3k-terminal-privacidade.html).

## Boas práticas

- Baixe o 3K Terminal só [deste repositório](https://github.com/3kbusiness/3k-terminal-releases/releases) ou da App Store.
- Proteja a conta do Tailscale com verificação em duas etapas.
- Não mande o QR code, o link nem o código de pareamento para ninguém.
- Perdeu um aparelho? [Tire o acesso dele](conectar.md#tirar-um-aparelho) e remova-o também no [painel do Tailscale](https://login.tailscale.com/admin/machines).
- Não use o `tailscale funnel` com o 3K Terminal: ele deixa o endereço aberto na internet.

## Encontrou uma falha de segurança?

Não abra uma issue. Avise pela [página de suporte](https://3kbusiness.com.br/3k-terminal.html).
