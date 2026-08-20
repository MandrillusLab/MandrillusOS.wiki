# Welcome to the MandrillusOS wiki!

This place is dedicated to my notes and first impressions along the development. It is under construction.

---

# Mosa.Tool.Launcher.Console — Referência Rápida de Flags

> Não existe `--help` embutido nesta ferramenta. Esta referência foi compilada diretamente do código-fonte oficial ([`CommandLineArguments.cs`](https://github.com/mosa/MOSA-Project/blob/master/Source/Mosa.Utility.Configuration/CommandLineArguments.cs)), já que a documentação oficial e a UI não cobrem todas as flags disponíveis.
>
> **Sintaxe**: flags usam prefixo de dash único (`-flag`, não `--flag`). Argumentos não reconhecidos são tratados como caminho de arquivo de origem, o que gera o erro `File <args> does not exist` se você tentar usar `--help` ou uma flag inexistente.
>
> **Uso básico**: `Mosa.Tool.Launcher.Console.exe <caminho-da-dll> [flags...]`

---

## Saída e formato de imagem

| Flag | Efeito |
|---|---|
| `-destination <path>` | Pasta de saída da imagem gerada. **Substitui o padrão `%TEMP%\MOSA`.** |
| `-image <path>` | Nome/caminho do arquivo de imagem final |
| `-img` | Formato de imagem: IMG (padrão) |
| `-vhd` | Formato de imagem: VHD (Microsoft Virtual Hard Disk) |
| `-vdi` | Formato de imagem: VDI (VirtualBox) |
| `-vmdk` | Formato de imagem: VMDK (VMware) |
| `-volume-label <name>` | Rótulo do volume do disco |
| `-blocks <n>` | Número de blocos do disco |
| `-bios` | Firmware: BIOS legado |
| `-uefi` | Firmware: UEFI |
| `-firmware <bios\|uefi>` | Alternativa explícita para definir firmware |

## Plataforma

| Flag | Efeito |
|---|---|
| `-platform <x86\|x64\|ARM32\|ARM64>` | Define a plataforma-alvo |
| `-x86` / `-x64` / `-arm32` / `-arm64` | Atalhos para a flag acima |

## Emulador / execução

| Flag | Efeito |
|---|---|
| `-emulator <qemu\|vmware\|bochs\|virtualbox>` | Seleciona o emulador |
| `-qemu` / `-vmware` / `-bochs` / `-virtualbox` | Atalhos para a flag acima |
| `-memory <MB>` | Memória RAM da VM |
| `-cores <n>` | Número de cores de CPU |
| `-display` / `-display-off` | Liga/desliga a exibição gráfica do emulador |
| `-acceleration` | Ativa aceleração de hardware |
| `-gdb` | Habilita suporte a GDB |
| `-timeout <segundos>` | Tempo máximo de execução do emulador |

## Debug e diagnóstico

| Flag | Efeito |
|---|---|
| `-debug` | Habilita saída de debug via serial |
| `-diagnostic` / `-diag` | Modo de diagnóstico do compilador |
| `-stats` | Emite estatísticas de compilação |
| `-check` | Modo de verificação (check mode) |

## Comportamento do Launcher

| Flag | Efeito |
|---|---|
| `-autoexit` / `-autoexit-off` | Sai automaticamente após compilar/rodar |
| `-autolaunch` / `-autolaunch-off` | Inicia automaticamente o emulador após compilar |
| `-autostart` / `-autostart-off` | Inicia automaticamente o processo |

## Compilador (uso ocasional)

| Flag | Efeito |
|---|---|
| `-o <path>` | Arquivo de saída do compilador |
| `-threads <n>` | Número máximo de threads de compilação |
| `-threading` / `-threading-off` | Liga/desliga multithreading |
| `-path <path>` | Caminho de busca adicional (lista, pode repetir) |

## Níveis de otimização

| Flag | Efeito |
|---|---|
| `-o0` a `-o9` | Níveis de otimização crescentes (0 = nenhuma, 9 = máxima) |
| `-oNone` | Desativa todas as otimizações |
| `-oMax` | Otimização máxima |
| `-oSize` | Otimiza para tamanho de código |
| `-oFast` | Otimiza para velocidade de compilação |

> Cada nível `-oN` ativa/desativa um conjunto específico de otimizações individuais (SSA, value numbering, devirtualização, inlining, etc.). Para controle granular flag-a-flag, consulte o código-fonte diretamente — são ~150 combinações específicas, fora do escopo desta referência rápida.

---

## Exemplos práticos

**Compilar e rodar no QEMU, salvando a imagem numa pasta customizada:**
```powershell
Tools\Mosa.Tool.Launcher.Console.exe Mandrillus.Kernel.x86.dll -destination F:\repos\mandrillus-lab\Mandrillus\dist
```

**Gerar diretamente em formato VHD (para uso posterior no Hyper-V):**
```powershell
Tools\Mosa.Tool.Launcher.Console.exe Mandrillus.Kernel.x86.dll -destination F:\repos\mandrillus-lab\Mandrillus\dist -vhd
```

**Rodar com mais memória e múltiplos cores:**
```powershell
Tools\Mosa.Tool.Launcher.Console.exe Mandrillus.Kernel.x86.dll -memory 256 -cores 2
```

---

*Compilado manualmente a partir do código-fonte do MOSA Project (versão de referência: `2.6.1.1669`). Pode haver flags adicionais em versões futuras — consulte `CommandLineArguments.cs` no repositório oficial para a lista completa e atualizada.*
