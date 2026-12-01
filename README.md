# DexLan

**D**esktop **ex**tended over **LAN**: usa outro computador Linux da rede como **ecrã estendido**.

O DexLan cria um ecrã virtual no teu desktop (o sistema vê-o como um monitor normal),
envia a imagem desse ecrã pela rede e o outro computador mostra-a em ecrã inteiro.
Arrastas janelas para lá como farias com um monitor ligado por cabo.

![DexLan](docs/img/dexlan.png)
![DexLan Receiver](docs/img/dexlanReceiver.png)

## Requisitos

- **Computador principal:** Linux com GNOME em Wayland (Ubuntu 22.04+, Fedora, Debian 12+...).
  Em X11 também acaba funcionando, em modo experimental porque ainda nao testei na minha maquina, mas em VMs funcionou.
- **Computador que serve de ecrã:** qualquer Linux com ambiente gráfico.
- Os dois na mesma rede, ou ligados directamente por um cabo de rede.

## Instalação

Nos dois computadores:

```bash
git clone https://github.com/henriquecondela-dev/DexLan.git
cd DexLan
./install.sh
```

O `install.sh` verifica o sistema e instala o que faltar com o gestor de pacotes da
distribuição (apt, dnf, pacman, zypper ou apk). Só precisa de internet para isso, na
primeira vez. Depois funciona sem internet.

## Como usar

1. No computador que vai servir de ecrã abre **DexLan Receiver**.
2. No computador principal abre **DexLan**, escolhe de que lado fica o outro ecrã,
   escolhe o dispositivo na lista e carrega em **Estender ecrã**.
3. Da primeira vez, escreve o código de 6 dígitos que aparece no outro computador.
4. Arrasta janelas para o novo ecrã. Ao parar, voltam todas para o ecrã principal.

Para o receiver abrir sozinho ao ligar o computador:

```bash
mkdir -p ~/.config/autostart
cp ~/.local/share/applications/dexlan-receiver.desktop ~/.config/autostart/
```
Mas isso tambem podes fazer pelo ambiente grafico nas definicoes.

## Ligação por cabo

Com um cabo de rede directo entre os dois computadores a imagem fica mais estável e com
menos atraso. Não é preciso configurar nada no sistema: o DexLan cria um perfil
`DexLan-cabo` no NetworkManager quando detecta o cabo. O Wi-Fi continua a funcionar
ao mesmo tempo.

- **Automático:** cada lado escolhe um endereço `169.254.x.x`.
- **Manual:** defines o IP e a máscara (ex.: `192.168.50.1` e `192.168.50.2`, máscara
  `255.255.255.0`), na janela em *Cabo de rede > Configurar endereço* ou no terminal.

```bash
dexlan cable status
dexlan cable manual 192.168.50.1 255.255.255.0
dexlan cable auto
```

## Mudar o visual

A interface é HTML, CSS e JavaScript:


## Comandos

```bash
dexlan app                   # janela principal
dexlan receiver              # modo ecrã
dexlan host --connect IP     # sem janela
dexlan doctor                # verificar o sistema
dexlan setup                 # instalar dependências
dexlan cable status          # estado do cabo
dexlan cable manual IP MASK  # IP fixo no cabo
dexlan trust list            # dispositivos emparelhados
dexlan trust forget          # esquecer emparelhamentos
dexlan monitors              # listar monitores
dexlan uninstall --purge     # desinstalar tudo
```

## Desinstalar

```bash
./install.sh --uninstall           # remove o programa
./install.sh --uninstall --purge   # remove também definições, emparelhamentos e perfil do cabo
```
podes  desinstalar pela interface tambem  no canto superior direito.

## Estado

Versão 0.4. Funciona em GNOME Wayland (testado no Ubuntu 24.04). Ainda falta:
KDE e Sway, mais do que um ecrã virtual, áudio e baixar ainda mais o atraso.

Mais detalhes em [docs/como-funciona.md](docs/como-funciona.md).

## Licença

MIT
