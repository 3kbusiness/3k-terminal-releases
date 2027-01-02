# Usar no dia a dia

[Início](../README.md) · [Instalar](instalar.md) · [Conectar](conectar.md) · **Usar** · [Problemas](problemas.md) · [Atualizar](atualizar-e-desinstalar.md) · [Segurança](seguranca-e-privacidade.md)

- [Espaços, tabs e terminais](#espaços-tabs-e-terminais)
- [Agentes de IA](#agentes-de-ia)
- [Chat com os agentes](#chat-com-os-agentes)
- [Avisos](#avisos)
- [Revisar alterações](#revisar-alterações)
- [Áudio vira texto](#áudio-vira-texto)
- [Telegram e WhatsApp](#telegram-e-whatsapp)
- [Arquivo de configuração](#arquivo-de-configuração)
- [Atalhos de teclado](#atalhos-de-teclado)

## Espaços, tabs e terminais

- Um **espaço** é um projeto ou assunto. Dentro dele ficam as **tabs**, e cada tab pode ser dividida em vários terminais.
- Os terminais rodam no computador. Fechar o app ou perder a internet no celular não interrompe nada.
- Reiniciou o computador? Os espaços, as tabs e as pastas voltam, com terminais novos, e as conversas do Claude Code e do Codex são retomadas.
- O menu **…** de cada terminal divide a tela, renomeia e fecha.
- **Ir para…** (a lupa) acha qualquer espaço, tab ou terminal pelo nome, pela pasta ou pelo agente.

## Agentes de IA

O 3K Terminal reconhece agentes como Claude Code, Codex, OpenCode e Gemini e mostra a situação de cada um:

| Situação | O que quer dizer |
|---|---|
| **Precisa de você** | Fez uma pergunta ou pediu permissão |
| **Trabalhando** | Está executando |
| **Concluído** | Terminou, e você ainda não viu |
| **Ocioso** | Parado, sem nada novo |

No celular, a tela **Início** mostra primeiro quem precisa de você. Um agente do Claude parado pode ir para **standby**, no menu **…**: ele libera a memória do computador, e **Retomar** traz a conversa de volta.

O **Novo agente** mostra o que está instalado no servidor. Em **Configurações → Agentes**, crie os seus, com nome e comando próprios.

## Chat com os agentes

O terminal do Claude Code, do Codex e do OpenCode (versão 2) pode ser visto como conversa. O botão no topo do terminal alterna entre chat e terminal.

- Perguntas e pedidos de permissão viram botões.
- Fotos e arquivos entram pelo **+** da caixa de mensagem. No computador, também dá para colar ou arrastar.
- Digite **/** para ver os comandos.
- No Codex e no OpenCode, toque no **modelo** para trocar. A estrela deixa os seus no topo da lista. No Codex, é preciso a versão 0.164 ou mais nova.
- O plano aparece como um documento e diz se está esperando você, aprovado ou não aprovado.
- As linhas que saíram e as que entraram aparecem em vermelho e verde. Toque numa ferramenta para ver o comando, a saída e os arquivos por inteiro.
- As respostas rápidas do celular mudam em **Configurações → Chat**.

### A caixa de mensagem do seu jeito

Em **Configurações → Aparência → Caixa de mensagem**, você escolhe:

- **O que aparece** na linha de baixo (modelo, branch, contexto, consumo e outros), de que lado e o que vai também para o celular.
- **Botões seus:** um toque manda uma mensagem ou um comando ao agente, põe um texto na caixa ou abre um link. O que não couber na caixa fica no **+**.
- **As cores** de cada modo de permissão.

Cada aparelho guarda a própria escolha.

## Avisos

Em **Configurações → Avisos**, escolha se quer saber quando um agente **terminou** e quando **precisa de você**.

No iPhone, os avisos chegam mesmo com o app fechado e, em perguntas com poucas opções, dá para responder pelo próprio aviso. De fábrica, o celular só avisa sobre os agentes que você acionou por ele; isso também muda ali.

## Revisar alterações

Em pastas com Git, o painel **Revisão** lista os arquivos alterados e mostra o que saiu e o que entrou. Ele só lê: não faz commit nem descarta nada.

## Áudio vira texto

O microfone da caixa de mensagem transcreve o que você fala, e você confere antes de enviar. Ele aparece depois que você escolhe um serviço em **Configurações → Transcrição**: OpenAI, Groq ou um que rode no seu computador. Os dois primeiros pedem uma chave sua e podem ter custo.

## Telegram e WhatsApp

Em **Configurações → Integrações**, ligue o computador ao Telegram ou ao WhatsApp para conversar com os agentes por lá. O **?** de cada tela explica o que é preciso.

## Arquivo de configuração

Agentes, aparência, cores, fonte, chat, avisos e atalhos também podem ser mudados num arquivo só, o `config.json` do servidor, com a explicação de cada opção. Abra em **Configurações → Arquivo de configuração**. Salvou, vale na hora; se algo ficar errado, o app diz a linha e mantém o que estava antes.

## Atalhos de teclado

No computador. Todos podem ser trocados em **Configurações → Atalhos de teclado**.

| Ação | Atalho |
|---|---|
| Ir para… | `Ctrl` `Shift` `P` |
| Novo espaço | `Alt` `S` |
| Ir para o espaço 1 a 9 | `Alt` `1` … `9` |
| Nova tab | `Alt` `T` |
| Tab anterior / próxima | `Alt` `Shift` `←` / `→` |
| Agente anterior / próximo | `Ctrl` `Alt` `↑` / `↓` |
| Dividir lado a lado | `Alt` `D` |
| Dividir empilhado | `Alt` `Shift` `D` |
| Mudar de terminal | `Alt` + setas |
| Terminal em tela cheia | `Alt` `Z` |
| Fechar terminal | `Alt` `W` |
| Mostrar ou esconder a barra lateral | `Alt` `B` |
| Mostrar ou esconder a revisão | `Ctrl` `Shift` `G` |
| Aumentar / diminuir a fonte | `Alt` `=` / `Alt` `-` |
