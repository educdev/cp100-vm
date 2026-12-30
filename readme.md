# Documentação Oficial — Arquitetura CP100 (v1.0)
**CPU Virtual de 16/24 bits + Assembler Oficial**

---

## 1. Como Compilar e Executar (CLI)

Tanto o Assembler quanto a VM operam diretamente via linha de comando recebendo o arquivo como argumento:

### 1. Compilar um código Assembly (`.asm`)
```bash
./cp100_asm programa.asm
```
* Lê o arquivo fonte passado no argumento (`programa.asm`) e gera o binário **`rom.bin`** no diretório atual.

### 2. Executar o binário na VM (`./papiro`)
```bash
./papiro rom.bin
```
* Carrega o arquivo binário informado (`rom.bin`) na memória a partir de `0x00000` e inicia a execução da CPU.

---

## 2. Visão Geral do Hardware
* **Memória RAM Total:** `1 MB` (`0x00000` até `0xFFFFF` — endereçamento de 24 bits, Little-Endian)
* **VRAM (Memória de Vídeo):** `0x80000` até `0x80ABE`
  * **Resolução Texto:** `50` colunas × `55` linhas (`2.750` bytes, 1 byte ASCII por célula)
  * **Fórmula da posição na tela:** `0x80000 + (linha * 50) + coluna`
* **Pilha (Stack):** Cresce para baixo (`SP` decrementa de 2 em 2 bytes no `PUSH`/`CALL` e incrementa no `POP`/`RET`).

---

## 3. Registradores
A CPU possui **7 registradores de 16 bits** mapeados para o programador:

| Registrador | Código (3 bits) | Função / Observação |
| :--- | :---: | :--- |
| **`POL`** | `001` | Parte baixa (16 bits) do ponteiro de memória **`PO`** |
| **`POH`** | `010` | Parte alta (16 bits) do ponteiro **`PO`** (`PO = (POH << 16) | POL`) |
| **`SPL`** | `011` | Parte baixa (16 bits) do ponteiro de pilha **`SP`** |
| **`SPH`** | `100` | Parte alta (16 bits) do ponteiro **`SP`** (`SP = (SPH << 16) | SPL`) |
| **`ACL`** | `101` | Acumulador baixo (16 bits) de **`AC`** |
| **`ACH`** | `110` | Acumulador alto (16 bits) de **`AC`** (`AC = (ACH << 16) | ACL`) |
| **`IDX`** | `111` | Registrador de índice / contador / leitura de teclado |

### Flags de Status
* **`OV` (Overflow):** `1` se `ADD` ultrapassar `65535` (`0xFFFF`).
* **`UD` (Underflow / Below):** `1` se `SUB` resultar `< 0`, ou se `rg1 < rg2` no `CMP`.
* **`EQ` (Equal):** `1` se `rg1 == rg2` no `CMP`.
* **`ZE` (Zero):** `1` se o resultado de `ADD` ou `SUB` for `0`.
* **`HLT` (Halt):** `1` quando a CPU para (`HLT` ou erro de endereço inválido).

---

## 4. Conjunto de Instruções (ISA)

### A. Movimentação e Aritmética (2 bits superiores: `01`, `10`, `11`)
| Sintaxe | Tamanho | Descrição |
| :--- | :---: | :--- |
| `MOV REG1, REG2` | 1 byte | Copia o valor de `REG2` para `REG1`. |
| `MOV REG1, IMM16` | 3 bytes | Carrega um valor de 16 bits (ou endereço de `label`) em `REG1`. |
| `ADD REG1, REG2` | 1 byte | `REG1 = REG1 + REG2` (atualiza `OV` e `ZE`). |
| `ADD REG1, IMM16` | 3 bytes | `REG1 = REG1 + IMM16` (atualiza `OV` e `ZE`). |
| `SUB REG1, REG2` | 1 byte | `REG1 = REG1 - REG2` (atualiza `UD` e `ZE`). |
| `SUB REG1, IMM16` | 3 bytes | `REG1 = REG1 - IMM16` (atualiza `UD` e `ZE`). |

### B. Comparação (`Opcode 3`)
| Sintaxe | Tamanho | Descrição |
| :--- | :---: | :--- |
| `CMP REG1, REG2` | 2 bytes | Compara `REG1` com `REG2` (atualiza `EQ` e `UD`). |
| `CMP REG1, IMM16` | 4 bytes | Compara `REG1` com `IMM16` (atualiza `EQ` e `UD`). |

### C. Memória, Pilha e Bloco (`[PO]` e `[AC]`)
| Sintaxe | Opcode | Tamanho | Descrição |
| :--- | :---: | :---: | :--- |
| `LD REG` | `17` | 2 bytes | Lê **16 bits** da RAM no endereço `PO` para `REG`. |
| `ST REG` | `18` | 2 bytes | Escreve **16 bits** de `REG` na RAM no endereço `PO`. |
| `LDB REG` | `24` | 2 bytes | Lê **1 byte** da RAM no endereço `PO` para `REG`. |
| `STB REG` | `25` | 2 bytes | Escreve o byte baixo de `REG` na RAM no endereço `PO`. |
| `STB BYTE` | `26` | 2 bytes | Escreve um byte imediato (`0x..`, `'A'`, decimal) no endereço `PO`. |
| `PUSH REG` | `19` | 2 bytes | Empilha `REG` (16 bits) em `SP - 2`. |
| `POP REG` | `20` | 2 bytes | Desempilha 16 bits de `SP` para `REG`. |
| `MCPY` | `27` | 1 byte | Copia `IDX` bytes da origem `PO` para o destino `AC` (`memmove`). |

### D. Saltos e Sub-rotinas (Endereços de 24 bits ou `PO`)
| Sintaxe | Opcode (`ADDR` / `PO`) | Tamanho | Condição |
| :--- | :---: | :---: | :--- |
| `JMP ADDR` / `JMP PO` | `2` / `1` | 4B / 1B | Salto incondicional. |
| `JE ADDR` / `JE PO` | `4` / `5` | 4B / 1B | Salta se igual (`EQ == 1`). |
| `JNE ADDR` / `JNE PO` | `6` / `7` | 4B / 1B | Salta se diferente (`EQ == 0`). |
| `JZ ADDR` / `JZ PO` | `8` / `9` | 4B / 1B | Salta se zero (`ZE == 1`). |
| `JNZ ADDR` / `JNZ PO` | `10` / `11` | 4B / 1B | Salta se não zero (`ZE == 0`). |
| `JB ADDR` / `JB PO` | `12` / `13` | 4B / 1B | Salta se menor (`UD == 1`). |
| `JA ADDR` / `JA PO` | `14` / `15` | 4B / 1B | Salta se maior (`UD == 0 && EQ == 0`). |
| `CALL ADDR` / `CALL PO` | `21` / `22` | 4B / 1B | Empilha `PC` (32 bits) e salta para a rotina. |
| `RET` | `23` | 1 byte | Desempilha endereço de retorno e volta ao `PC`. |

### E. Sistema, Vídeo e Entrada (I/O)
| Sintaxe | Opcode | Tamanho | Descrição |
| :--- | :---: | :---: | :--- |
| `NOP` | `0` | 1 byte | Não faz nada. |
| `HLT` | `16` | 1 byte | Para a execução da CPU (`HLT = 1`). |
| `KEY REG` | `28` | 2 bytes | Lê a próxima tecla pressionada (Raylib `GetKeyPressed()`) em `REG`. |
| `KDW REG` | `29` | 2 bytes | Checa se a tecla com código em `REG` está pressionada (`1` = sim, `0` = não). |
| `VSYNC` | `30` | 1 byte | Sinaliza à VM que o frame na VRAM está pronto para ser desenhado na tela e aguarda o próximo ciclo de quadro (60 FPS). |

---

## 5. Sintaxe do Assembler (`CP100 ASSEMBLER`)
* **Entrada via CLI:** `./cp100_asm <arquivo.asm>` → **Saída:** `rom.bin`
* **Formatos numéricos aceitos:**
  * Decimal: `50`, `2750`
  * Hexadecimal: `0x3A20`, `0xFF`
  * Binário: `0b1010`
  * Caractere ASCII: `'A'`, `'#'`
* **Labels:** Declarados com `nome:` em linha própria e referenciados pelo nome em saltos (`JMP nome`) ou carregamentos (`MOV POL, nome`).
* **Diretiva `DB`:** Grava bytes ou strings diretas na ROM (`DB 0xFF`, `DB 'A'`, `DB "HELLO WORLD"`).
## 6. Assembler Download
**https://gofile.io/d/RgId4fr4**
