# Conectar um aparelho

[Início](../README.md) · [Instalar](instalar.md) · **Conectar** · [Usar](usar.md) · [Problemas](problemas.md) · [Atualizar](atualizar-e-desinstalar.md) · [Segurança](seguranca-e-privacidade.md)

Cada aparelho é pareado uma vez com cada computador. Depois disso, ele entra direto.

Antes de começar, confira que o [3K Terminal está instalado](instalar.md) no computador e que o Tailscale está ligado nos dois, com a mesma conta.

## 1. Gere o código no computador

| Onde | Como |
|---|---|
| **Na primeira vez** | Abra o app e escolha **Este computador é o servidor** |
| **Depois, no app** | Abra o servidor → **Aparelhos pareados** → **Parear aparelho** |
| **Sem abrir o app** | No Windows: menu Iniciar → **Parear aparelho com este PC**. No Mac e no Linux: `3k-terminais parear` |

Aparecem um QR code, um link e um código. Eles valem por **10 minutos** e servem para **um aparelho**.

## 2. Leia no outro aparelho

- **Celular ou tablet:** no 3K Terminal, toque em **Ler o QR code** (ou em **Adicionar servidor**, se já houver outro) e aponte para a tela.
- **Outro computador:** copie o link e, no 3K Terminal, use **Adicionar servidor** e cole o link.
- **Sem câmera e sem link:** em **Adicionar servidor**, digite o endereço do computador e o código.

O computador entra na lista de servidores do app. Dá para adicionar quantos quiser.

## Pelo navegador

Em qualquer aparelho com o Tailscale ligado na mesma conta, abra:

```text
https://<nome-do-computador>.<sua-rede>.ts.net:17420
```

O jeito mais fácil é rodar o pareamento no computador: a linha **Navegador** mostra o endereço pronto, já com o código. O nome do computador e o da rede também aparecem no [painel do Tailscale](https://login.tailscale.com/admin/machines).

## Tirar um aparelho

Perdeu o celular ou trocou de computador? Tire o acesso:

- **No app:** abra o servidor → **Aparelhos pareados** → **Revogar**.
- **No computador:** `3k-terminais dispositivos` mostra a lista e `3k-terminais revogar <id>` tira o aparelho.

O acesso cai na hora. **Remover** o servidor da lista só faz o app esquecer dele; para tirar o acesso, revogue.

## Dar acesso a outra pessoa

De fábrica, só entra quem usa a mesma conta do Tailscale que o computador. Para liberar outra pessoa:

1. Ela precisa estar na sua rede do Tailscale.
2. No app, abra **Configurações → Ajustes do servidor → Quem pode entrar** e escreva o login dela no Tailscale.
3. Pareie o aparelho dela, como acima.

Quem entra usa os terminais como se fosse você. Libere só para pessoas de confiança.

---

Não conectou? Veja [Resolver problemas](problemas.md).
