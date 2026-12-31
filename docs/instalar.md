# Instalar

[Início](../README.md) · **Instalar** · [Conectar](conectar.md) · [Usar](usar.md) · [Problemas](problemas.md) · [Atualizar](atualizar-e-desinstalar.md) · [Segurança](seguranca-e-privacidade.md)

- [Antes: o Tailscale](#antes-o-tailscale)
- [Windows](#windows)
- [macOS](#macos)
- [Linux](#linux)
- [iPhone e iPad](#iphone-e-ipad)
- [Android](#android)

## Antes: o Tailscale

O Tailscale cria uma rede privada entre os seus aparelhos. O 3K Terminal usa essa rede para o celular chegar ao computador de qualquer lugar.

1. Instale o [Tailscale](https://tailscale.com/download) no computador e no aparelho que vai acessar.
2. Entre com a **mesma conta** nos dois e deixe-o ligado.
3. Recomendado: em [DNS, no painel do Tailscale](https://login.tailscale.com/admin/dns), ligue **MagicDNS** e **HTTPS Certificates**. Com isso o endereço do computador ganha um certificado, que o navegador exige para usar o microfone.

## Windows

1. Baixe o [3K-Terminal-Setup.exe](https://github.com/3kbusiness/3k-terminal-releases/releases/latest/download/3K-Terminal-Setup.exe) e abra.
2. Se aparecer **"O Windows protegeu o computador"**, clique em **Mais informações** → **Executar assim mesmo**. O aviso aparece porque o instalador não tem assinatura digital.
3. Escolha o tipo de instalação:

   | Opção | Quando usar |
   |---|---|
   | **App + este PC pode ser controlado pelos apps** | Este é o computador que tem os terminais |
   | **Só o app (para controlar outros PCs)** | Você só vai acessar outro computador |

4. No fim, marque **Gerar código para parear um celular agora** se quiser já ligar o celular.

O 3K Terminal passa a iniciar junto com o Windows.

## macOS

Precisa do macOS 12 ou mais novo. Na [página de versões](https://github.com/3kbusiness/3k-terminal-releases/releases) há dois arquivos:

| Arquivo | Quando usar |
|---|---|
| `…-macOS.pkg` | Este é o Mac que tem os terminais (instala também o app) |
| `…-macOS-somente-app.dmg` | Você só vai acessar outro computador |

1. Baixe o arquivo e abra.
2. O macOS vai avisar que não conseguiu verificar o desenvolvedor, porque o instalador não tem assinatura da Apple. Feche o aviso, abra **Ajustes do Sistema → Privacidade e Segurança**, role até o fim e clique em **Abrir Mesmo Assim**. Em versões mais antigas do macOS, basta clicar no arquivo com o botão direito → **Abrir**.
3. Siga o instalador até o fim.

Com o `.pkg`, o acesso aos terminais inicia junto com o Mac, e o comando `3k-terminais` fica disponível no Terminal.

## Linux

A versão mais recente para Linux é a [0.49.0](https://github.com/3kbusiness/3k-terminal-releases/releases/tag/v0.49.0). Baixe o pacote do seu sistema e, na pasta do arquivo, rode:

```bash
# Ubuntu e Debian
sudo apt install ./3K-Terminal-0.49.0-linux-amd64.deb

# Fedora
sudo dnf install ./3K-Terminal-0.49.0-linux-x86_64.rpm
```

Libere, uma vez, o certificado do Tailscale para o seu usuário:

```bash
sudo tailscale set --operator=$USER
```

O 3K Terminal inicia quando você entra na sua sessão. Para conferir se está tudo certo, rode `3k-terminais status`.

Na mesma página há também um `.tar.gz` só com o app e outro só com o acesso aos terminais (inclusive para ARM), para outras distribuições e servidores sem tela.

## iPhone e iPad

Baixe na [App Store](https://apps.apple.com/br/app/3k-terminal/id6823224702). Precisa do iOS 15 ou mais novo e, por enquanto, está disponível na loja do Brasil. As versões da App Store podem chegar um pouco depois das do computador.

## Android

1. No celular, baixe o [`.apk` da versão 0.49.0](https://github.com/3kbusiness/3k-terminal-releases/releases/download/v0.49.0/3K-Terminal-0.49.0-android.apk), a mais recente para Android.
2. Abra o arquivo. O Android pede permissão para instalar apps dessa fonte: permita para o navegador que você usou.

---

Próximo passo: [conectar um aparelho](conectar.md).
