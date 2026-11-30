# Proxis Station — instaladores

Somente instaladores. O código-fonte não é publicado aqui.

Baixe na aba **Releases**. Cada versão do servidor tem uma release (`v<versão>`), e o cliente de cada marca tem a sua (`cliente-<marca>-v<versão>`). Todas trazem um `SHA256SUMS` para conferir os arquivos.

## Servidor — release `v2.5.86`

| Arquivo | Para quê |
|---|---|
| `ProxisStation-Servidor-2.5.86-Setup.exe` | Servidor Windows (Windows 10/11 e Windows Server 2022, 64 bits). Convive com o stream163-vms na mesma máquina. |
| `proxis-station-server_2.5.86_amd64.deb` | Servidor Linux (Ubuntu 22.04, 24.04 e 26.04). Atualiza o 2.4.x mantendo dados, configuração e porta. |
| `SHA256SUMS` | Somas para conferir os arquivos |

O servidor é o mesmo para todas as marcas.

### Windows

Execute `ProxisStation-Servidor-2.5.86-Setup.exe` como administrador. Serviço `ProxisStation`, programa em `C:\Program Files\Proxis Station`, dados em `C:\ProgramData\ProxisStation`. A atualização faz backup antes de trocar o programa e mantém dados e porta. A instalação pergunta a porta: **Porta padrão (8080)** ou **Personalizar a porta**; com a 8080 ocupada, sugere a primeira livre. Instalação silenciosa:

```
ProxisStation-Servidor-2.5.86-Setup.exe /S /PORTA=8081
```

### Linux

```bash
sudo NEEDRESTART_SUSPEND=1 apt install ./proxis-station-server_2.5.86_amd64.deb
```

A subida depois de atualizar leva cerca de 80 s até `bancos abertos` no log (`journalctl -u proxis-station -f`). A porta é mantida; trocar depois: `sudo dpkg-reconfigure proxis-station-server`.

Instalação sem tela com porta definida:

```bash
echo "proxis-station-server proxis-station-server/porta_modo select Personalizar a porta" | sudo debconf-set-selections
echo "proxis-station-server proxis-station-server/porta string 8081" | sudo debconf-set-selections
sudo DEBIAN_FRONTEND=noninteractive apt install -y ./proxis-station-server_2.5.86_amd64.deb
```

## Clientes Windows 10/11 (64 bits) — um por marca

| Marca | Release | Instalador |
|---|---|---|
| JCM | `cliente-jcm-v2.5.85` | `JCM.VMS_2.5.85_x64-setup.exe` |
| Delmoro | `cliente-delmoro-v2.5.85` | `Delmoro.VMS_2.5.85_x64-setup.exe` |
| Bertuol | `cliente-bertuol-v2.5.85` | `Bertuol.VMS_2.5.85_x64-setup.exe` |
| Campo Rural | `cliente-camporural-v2.5.85` | `Campo.Rural.VMS_2.5.85_x64-setup.exe` |
| VF Gomes | `cliente-vfgomes-v2.5.85` | `VF.Gomes.VMS_2.5.85_x64-setup.exe` |
| Flamboyan | `cliente-flamboyan-v2.5.85` | `Flamboyan.VMS_2.5.85_x64-setup.exe` |
| Alphaville Palmas 1 | `cliente-alphaville-v2.5.85` | `Alphaville.VMS_2.5.85_x64-setup.exe` |
| GMP | `v2.5.86` | `GMP.VMS_2.5.86_x64-setup.exe` |
| Tecno I | `cliente-tecnoi-v2.5.85` | `Tecno.I.VMS_2.5.85_x64-setup.exe` |
| Nutribras | `cliente-nutribras-v2.5.85` | `Nutribras.VMS_2.5.85_x64-setup.exe` |
| Big Master | `cliente-bigmaster-v2.5.85` | `Big.Master.VMS_2.5.85_x64-setup.exe` |
| Alphaville Campo Grande 1 | `cliente-alphavillecg1-v2.5.85` | `Alphaville.Campo.Grande.1.VMS_2.5.85_x64-setup.exe` |
| Alphaville Campo Grande 2 | `cliente-alphavillecg2-v2.5.85` | `Alphaville.Campo.Grande.2.VMS_2.5.85_x64-setup.exe` |
| Alphaville Campo Grande 3 | `cliente-alphavillecg3-v2.5.85` | `Alphaville.Campo.Grande.3.VMS_2.5.85_x64-setup.exe` |
| Alphaville Campo Grande 4 | `cliente-alphavillecg4-v2.5.85` | `Alphaville.Campo.Grande.4.VMS_2.5.85_x64-setup.exe` |
| Proxis Station (SAFEPROXIS) | `v2.5.86` | `Proxis.Station_2.5.86_x64-setup.exe` |

Execute o instalador (instala para todos os usuários do computador) e adicione o servidor como `IP:porta`. GMP e SAFEPROXIS estão na 2.5.86, com a busca direta ao gravador e o ffmpeg no instalador; as demais marcas seguem na 2.5.85. Os clientes conversam com servidores 2.4.3 ou mais novos; nas versões antigas, as telas novas mostram "Indisponível neste servidor".

As releases anteriores (até a `v2.4.3`) continuam disponíveis com os instaladores daquela época.
