# Config.plist - Ajustes para macOS Sonoma

Este documento detalha as alterações específicas necessárias no `config.plist` para compatibilidade com macOS Sonoma.

## 🎯 Mudanças Obrigatórias

### 1. Misc → Security → SecureBootModel

**Localização**: `Misc → Security → SecureBootModel`

**Valor atual**: Provavelmente `Default` ou não configurado

**Valor recomendado para Sonoma**:
```xml
<key>SecureBootModel</key>
<string>Default</string>
```

**Alternativas**:
- `Disabled` - Para testes iniciais (menos seguro)
- `j185` - Específico para iMac20,1 (produção)

### 2. NVRAM → boot-args

**Localização**: `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`

**Configuração recomendada**:

```xml
<key>boot-args</key>
<string>-v keepsyms=1</string>
```

**Boot-args úteis**:
- `-v` - Modo verbose (ver logs de boot)
- `keepsyms=1` - Manter símbolos em kernel panics
- `debug=0x100` - Desabilitar watchdog para debugar panics
- `alcid=1` - Force layout-id do AppleALC (se necessário)
- `igfxonln=1` - Force todas as saídas online (se tiver problemas com display)

### 3. Kernel → Quirks

**Localização**: `Kernel → Quirks`

**Verificar estes valores**:

```xml
<key>AppleCpuPmCfgLock</key>
<false/>

<key>AppleXcpmCfgLock</key>
<false/>

<key>DisableIoMapper</key>
<true/>  <!-- Se VT-d estiver habilitado no BIOS -->

<key>DisableLinkeditJettison</key>
<true/>  <!-- OBRIGATÓRIO para Lilu -->

<key>PanicNoKextDump</key>
<true/>

<key>PowerTimeoutKernelPanic</key>
<true/>

<key>XhciPortLimit</key>
<false/>  <!-- Deve ser false, use USBMap.kext -->
```

### 4. DeviceProperties → iGPU (UHD 630)

**Localização**: `DeviceProperties → Add → PciRoot(0x0)/Pci(0x2,0x0)`

**Configuração para iMac20,1 + UHD 630**:

```xml
<key>PciRoot(0x0)/Pci(0x2,0x0)</key>
<dict>
    <key>AAPL,ig-platform-id</key>
    <data>BwCbPg==</data>
    
    <key>device-id</key>
    <data>m5sAAA==</data>
    
    <key>framebuffer-patch-enable</key>
    <data>AQAAAA==</data>
    
    <key>framebuffer-con0-enable</key>
    <data>AQAAAA==</data>
    <key>framebuffer-con0-pipe</key>
    <data>EgAAAA==</data>
    <key>framebuffer-con0-busid</key>
    <data>BQAAAA==</data>
    <key>framebuffer-con0-type</key>
    <data>AAgAAA==</data>
    
    <key>framebuffer-con1-enable</key>
    <data>AQAAAA==</data>
    <key>framebuffer-con1-pipe</key>
    <data>EgAAAA==</data>
    <key>framebuffer-con1-busid</key>
    <data>BAAAAA==</data>
    <key>framebuffer-con1-type</key>
    <data>AQAAAA==</data>
    
    <key>framebuffer-con2-enable</key>
    <data>AQAAAA==</data>
    <key>framebuffer-con2-pipe</key>
    <data>EgAAAA==</data>
    <key>framebuffer-con2-busid</key>
    <data>BAAAAA==</data>
    <key>framebuffer-con2-type</key>
    <data>AAgAAA==</data>
    
    <key>hda-gfx</key>
    <string>onboard-1</string>
    
    <key>model</key>
    <string>Intel UHD Graphics 630</string>
</dict>
```

**Valores em Base64 decodificados**:
- `AAPL,ig-platform-id`: `0x07009B3E` (para desktop iGPU)
- `device-id`: `0x9B3E0000` (spoof para UHD 630)

### 5. PlatformInfo → Generic

**Localização**: `PlatformInfo → Generic`

**Verificar SMBIOS**:

```xml
<key>SystemProductName</key>
<string>iMac20,1</string>
```

**Importante**: 
- Mantenha seus seriais atuais (MLB, SystemSerialNumber, SystemUUID)
- iMac20,1 é o SMBIOS correto para 10700K + iGPU

### 6. UEFI → Output

**Localização**: `UEFI → Output`

```xml
<key>TextRenderer</key>
<string>BuiltinGraphics</string>

<key>Resolution</key>
<string>Max</string>

<key>UIScale</key>
<integer>0</integer>  <!-- ou 2 para HiDPI -->

<key>GopPassThrough</key>
<false/>
```

### 7. UEFI → Quirks

**Localização**: `UEFI → Quirks`

```xml
<key>EnableVectorAcceleration</key>
<true/>

<key>RequestBootVarRouting</key>
<true/>

<key>ResizeGpuBars</key>
<integer>-1</integer>

<key>UnblockFsConnect</key>
<false/>
```

## 🔧 Como Aplicar as Mudanças

### Método 1: ProperTree (Recomendado)

1. Abra config.plist com ProperTree
2. Navegue até cada seção listada acima
3. Altere os valores conforme especificado
4. Salve (Cmd+S ou Ctrl+S)
5. Faça OC Snapshot (Cmd+R) depois de atualizar kexts

### Método 2: OpenCore Configurator

1. Abra config.plist com OCC
2. Use as abas para navegar
3. Altere os valores
4. Salve

### Método 3: Manual (Avançado)

Edite o XML diretamente, mas **cuidado com erros de sintaxe**.

## ✅ Validação

Depois de fazer as mudanças, valide o config.plist:

### Online
https://opencore.slowgeek.com/

### OCValidate (local)
```bash
cd EFI/OC/
path/to/Utilities/ocvalidate/ocvalidate config.plist
```

## 📋 Checklist de Verificação

Antes de testar o boot:

- [ ] SecureBootModel configurado
- [ ] boot-args atualizado (pelo menos `-v`)
- [ ] DisableLinkeditJettison = true
- [ ] XhciPortLimit = false
- [ ] iGPU device properties corretas
- [ ] SMBIOS = iMac20,1
- [ ] Kexts atualizados (veja KEXTS-UPDATE-GUIDE.md)
- [ ] OC Snapshot executado
- [ ] Config validado (sem erros)

## 🔍 Valores Específicos Por Seção

### Resumo das Mudanças Críticas

| Seção | Chave | Valor |
|-------|-------|-------|
| Misc → Security | SecureBootModel | `Default` |
| Kernel → Quirks | DisableLinkeditJettison | `true` |
| Kernel → Quirks | XhciPortLimit | `false` |
| NVRAM → boot-args | boot-args | `-v keepsyms=1` |
| DeviceProperties | AAPL,ig-platform-id | `0x07009B3E` |
| DeviceProperties | device-id | `0x9B3E0000` |
| PlatformInfo | SystemProductName | `iMac20,1` |

## 🚨 Problemas Comuns

### Não boota após mudanças
- Remova `-v` do boot-args temporariamente
- Tente `SecureBootModel` = `Disabled`
- Verifique se todos os kexts foram atualizados

### Tela preta
- Verifique iGPU device properties
- Adicione `igfxonln=1` aos boot-args
- Confirme conexões de display em framebuffer patches

### Kernel Panic
- Adicione `debug=0x100` e `keepsyms=1`
- Verifique se Lilu está atualizado e carregando primeiro
- Confirme DisableLinkeditJettison = true

## 📖 Referências

- [OpenCore Install Guide](https://dortania.github.io/OpenCore-Install-Guide/)
- [Comet Lake Config.plist](https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html)
- [OpenCore Differences](https://github.com/acidanthera/OpenCorePkg/blob/master/Docs/Differences/Differences.pdf)
