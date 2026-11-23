# Manual Rápido: Clonagem do SSD Principal (Arch Linux) para SSD de Backup

Este guia descreve como clonar as partições do disco principal de **1 TB** (`sda1`, `sda2` e `sda3`, que ocupam os primeiros **222 GiB**) para o SSD de backup de **230 GB** a partir de um **LiveCD**.

---

## Layout de Referência do Disco Principal

| Partição | Início (Setor) | Fim (Setor) | Setores | Tamanho | Tipo |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `/dev/sdX1` | `2048` | `4095` | `2048` | `1 MiB` | BIOS boot |
| `/dev/sdX2` | `4096` | `2101247` | `2097152` | `1 GiB` | EFI System |
| `/dev/sdX3` | `2101248` | `465571839` | `463470592` | `221 GiB` | Linux filesystem |

* **Fim da última partição (`sda3`):** Setor `465571839` (`465.571.840` setores no total desde o setor `0`).
* **Tamanho total ocupado:** `227.330 MiB` (**222,00 GiB**).

---

## Passo a Passo (Via LiveCD)

### 1. Identificar os discos de Origem e Destino

Inicie o computador pelo **LiveCD** (sem montar as partições dos SSDs) e liste os discos conectados:

```bash
lsblk -o NAME,SIZE,MODEL,TYPE,FSTYPE
```

Ou verifique os detalhes de setores:

```bash
sudo fdisk -l
```

Anote as letras atribuídas a cada disco:
* **Disco de Origem (Principal):** `931.51 GiB` (ex: `/dev/sda`)
* **Disco de Destino (Backup):** `~230 GB` (ex: `/dev/sdb`)

> [!CAUTION]
> Confira com atenção qual dispositivo é `/dev/sda` e qual é `/dev/sdb` no LiveCD. Inverter `if=` (origem) e `of=` (destino) no comando `dd` sobrescreverá o seu disco principal.

---

### 2. Clonar o disco até o final da partição `sda3`

Execute o `dd` limitando a cópia aos primeiros `227.330 MiB` (`bs=10M count=22733`), o que copia a tabela de partições GPT, o bootloader e as partições `1`, `2` e `3` completas sem perder tempo lendo o espaço não alocado do disco de 1 TB:

```bash
sudo dd if=/dev/sda of=/dev/sdb bs=10M count=22733 status=progress conv=fsync
```

**Parâmetros utilizados:**
* `if=/dev/sda`: Disco de origem (aponte para o disco inteiro, sem número de partição).
* `of=/dev/sdb`: Disco de destino (backup).
* `bs=10M count=22733`: Copia exatos `227.330 MiB` (`465.571.840` setores de 512 bytes), encerrando no setor `465571839`.
* `status=progress`: Exibe o progresso e a taxa de transferência em tempo real.
* `conv=fsync`: Garante que todos os dados em cache sejam gravados fisicamente no SSD antes de finalizar.

> [!TIP]
> Se você alterar o tamanho da partição `sda3` no futuro, recalcule o `count` para blocos de `1M` dividindo `(Último_Setor + 1) / 2048`, ou rode sem `count` (`sudo dd if=/dev/sda of=/dev/sdb bs=64M status=progress conv=fsync`) até o disco menor atingir o limite de espaço.

---

### 3. Corrigir o cabeçalho secundário do GPT no disco de 230 GB

Como a tabela GPT original foi criada em um disco de 1 TB, é necessário reposicionar o cabeçalho GPT de backup para o final real do SSD de 230 GB:

```bash
sudo sgdisk -e /dev/sdb
```

*(Alternativa caso `sgdisk` não esteja instalado no LiveCD: execute `sudo fdisk /dev/sdb`, digite `w` e pressione **Enter**).*

---

### 4. Verificar a integridade da tabela clonada

Confirme se as três partições aparecem sem avisos de erro de GPT no disco de destino:

```bash
sudo fdisk -l /dev/sdb
```

---

### 5. Desligar e desconectar o SSD de backup

Desligue o sistema pelo LiveCD e **remova fisicamente o SSD de backup** antes de iniciar o Arch Linux normalmente:

```bash
sudo poweroff
```

> [!IMPORTANT]
> Como o `dd` cria um clone bit a bit, ambos os discos possuem **exatamente os mesmos `UUID` e `PARTUUID`**. Nunca inicie o seu Arch Linux com os dois SSDs conectados simultaneamente (especialmente se utilizar **BTRFS**), pois o kernel pode montar ou misturar os dois volumes de mesmo UUID e causar corrupção de dados.

