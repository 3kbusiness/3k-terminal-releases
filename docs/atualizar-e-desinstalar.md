# Atualizar e desinstalar

[Início](../README.md) · [Instalar](instalar.md) · [Conectar](conectar.md) · [Usar](usar.md) · [Problemas](problemas.md) · **Atualizar** · [Segurança](seguranca-e-privacidade.md)

## Atualizar

| Onde | Como chega a versão nova |
|---|---|
| **Windows** | O computador procura sozinho, e o app mostra **Atualizar** |
| **macOS e Linux** | Baixe o instalador novo e instale por cima |
| **iPhone e iPad** | Pela App Store |
| **Android** | Baixe o `.apk` novo e instale por cima. Se aparecer "App não instalado", desinstale a versão antiga, instale a nova e conecte de novo |
| **Navegador** | Junto com o computador que você acessa |

Atualizar não apaga nada: espaços, configurações e aparelhos pareados continuam. No Windows, os terminais abertos também.

Para o Windows parar de procurar versões, desligue **Procurar versões novas** em **Configurações → Ajustes do servidor**.

O que mudou em cada versão está na [página de versões](https://github.com/3kbusiness/3k-terminal-releases/releases).

## Desinstalar

Desinstalar fecha os terminais que estiverem abertos.

**Windows:** Configurações do Windows → **Aplicativos** → **3K Terminal** → **Desinstalar**.

**macOS** (instalado pelo `.pkg`): no Terminal, rode as linhas abaixo e reinicie o Mac.

```bash
launchctl bootout gui/$(id -u) /Library/LaunchAgents/br.com.tresk.terminais3k.agente.plist
sudo rm /Library/LaunchAgents/br.com.tresk.terminais3k.agente.plist /usr/local/bin/3k-terminais
sudo rm -r "/Library/Application Support/3K Terminal" "/Applications/3K Terminal.app"
```

**macOS** (só o app, pelo `.dmg`): arraste o 3K Terminal da pasta Aplicativos para o Lixo.

**Linux:**

```bash
sudo apt remove 3k-terminais    # Ubuntu e Debian
sudo dnf remove 3k-terminais    # Fedora
```

## Seus dados

A desinstalação mantém os espaços, as configurações e a lista de aparelhos, para o caso de você instalar de novo. Para apagar tudo, exclua também a pasta:

| Sistema | Pasta |
|---|---|
| Windows | `%APPDATA%\3k-terminais` |
| macOS | `~/Library/Application Support/3k-terminais` |
| Linux | `~/.config/3k-terminais` |
