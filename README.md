# Proxis Station — instaladores

Somente instaladores. O código-fonte não é publicado aqui.

Baixe na aba **Releases**. Cada versão do servidor tem uma release (`v<versão>`), e o cliente de cada marca tem a sua (`cliente-<marca>-v<versão>`). Todas trazem um `SHA256SUMS` para conferir os arquivos.

## Servidor — release `v2.5.85`

| Arquivo | Para quê |
|---|---|
| `proxis-station-server_2.5.85_amd64.deb` | Servidor Linux (Ubuntu 22.04, 24.04 e 26.04). Atualiza o 2.4.x mantendo dados, configuração e porta. |
| `SHA256SUMS` | Soma para conferir o arquivo |

O servidor é o mesmo para todas as marcas. O servidor Windows 2.5.85 ainda não foi publicado; os anteriores estão nas releases antigas.

```bash
sudo NEEDRESTART_SUSPEND=1 apt install ./proxis-station-server_2.5.85_amd64.deb
```

A subida depois de atualizar leva cerca de 80 s até `bancos abertos` no log (`journalctl -u proxis-station -f`). A porta é mantida; trocar depois: `sudo dpkg-reconfigure proxis-station-server`.

Instalação sem tela com porta definida:

```bash
echo "proxis-station-server proxis-station-server/porta_modo select Personalizar a porta" | sudo debconf-set-selections
echo "proxis-station-server proxis-station-server/porta string 8081" | sudo debconf-set-selections
sudo DEBIAN_FRONTEND=noninteractive apt install -y ./proxis-station-server_2.5.85_amd64.deb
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

Execute o instalador (instala para todos os usuários do computador) e adicione o servidor como `IP:porta`. O cliente 2.5.85 conversa com servidores 2.4.3 ou mais novos; nas versões antigas, as telas novas mostram "Indisponível neste servidor".

As releases anteriores (até a `v2.4.3`) continuam disponíveis com os instaladores daquela época.
