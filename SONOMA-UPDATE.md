# Atualização para macOS Sonoma

## Status Atual
- **macOS**: Ventura 13.1
- **OpenCore**: 0.8.8
- **SMBIOS**: iMac20,1
- **Hardware**: Intel i7-10700K + Z490M Gaming X + UHD 630

## ✅ Compatibilidade
Seu hardware é **100% compatível** com o macOS Sonoma:
- CPU Comet Lake (10ª geração) suportada
- iGPU UHD 630 suportada
- SMBIOS iMac20,1 suportado

## 📋 Checklist de Atualização

### 1. OpenCore (CRÍTICO)
**Versão Atual**: 0.8.8  
**Versão Recomendada**: 1.0.2 ou superior

**Arquivos para atualizar**:
- [ ] `EFI/OC/OpenCore.efi`
- [ ] `EFI/BOOT/BOOTx64.efi`
- [ ] `EFI/OC/Drivers/OpenRuntime.efi`
- [ ] `EFI/OC/Drivers/OpenCanopy.efi` (se usar GUI)

**Download**: https://github.com/acidanthera/OpenCorePkg/releases

### 2. Kexts (CRÍTICO)

#### Versões Atuais → Recomendadas para Sonoma

| Kext | Versão Atual | Versão Recomendada | Link |
|------|--------------|-------------------|------|
| Lilu | 1.6.3 | 1.6.7+ | [Link](https://github.com/acidanthera/Lilu/releases) |
| WhateverGreen | 1.6.3 | 1.6.6+ | [Link](https://github.com/acidanthera/WhateverGreen/releases) |
| AppleALC | 1.7.8 | 1.8.8+ | [Link](https://github.com/acidanthera/AppleALC/releases) |
| VirtualSMC | 1.3.0 | 1.3.2+ | [Link](https://github.com/acidanthera/VirtualSMC/releases) |
| IntelMausi | 1.0.7 | 1.0.7 | [Link](https://github.com/acidanthera/IntelMausi/releases) |
| SMCProcessor | 1.3.0 | 1.3.2+ | incluído com VirtualSMC |
| SMCSuperIO | 1.3.0 | 1.3.2+ | incluído com VirtualSMC |

**Nota**: USBMap.kext mantém a versão atual (específica do seu sistema)

### 3. Config.plist

#### Mudanças Necessárias para Sonoma:

**SecureBootModel**: 
- Recomendado: `Default` ou `Disabled` (para testes)
- Para produção: `j185` (iMac20,1)

**csr-active-config**:
- Valor atual: `00000000` (SIP habilitado)
- Para Sonoma: Manter ou usar `03000000` se tiver problemas

**boot-args**:
```
-v keepsyms=1
```
Para debug adicione: `debug=0x100`

#### NVRAM Específico para Sonoma:
```xml
<key>7C436110-AB2A-4BBB-A880-FE41995C9F82</key>
<dict>
    <key>boot-args</key>
    <string>-v</string>
    <key>csr-active-config</key>
    <data>AAAAAA==</data>
    <key>prev-lang:kbd</key>
    <data>ZW4tVVM6MA==</data>
    <key>run-efi-updater</key>
    <string>No</string>
</dict>
```

### 4. Misc → Security

**SecureBootModel**: `Default`  
**Vault**: `Optional`

### 5. Verificações BIOS/UEFI

Confirme no BIOS:
- [x] VT-d = Disabled (ou habilitar `DisableIoMapper`)
- [x] Fast Boot = Disabled
- [x] Secure Boot = Disabled
- [x] Serial Port = Disabled
- [x] Parallel Port = Disabled
- [x] CSM = Disabled
- [x] Above 4G Decoding = Enabled
- [x] Resizable BAR = Disabled
- [x] XHCI Hand-off = Enabled
- [x] SATA Mode = AHCI

## 🔄 Passo a Passo da Atualização

### Preparação
1. ✅ Fazer backup completo da EFI atual
2. ✅ Criar branch no git (já criado: `sonoma-update`)
3. ⏳ Baixar OpenCore 1.0.2+
4. ⏳ Baixar kexts atualizados
5. ⏳ Fazer backup do macOS atual (Time Machine)

### Atualização da EFI
1. Montar partição EFI
2. Fazer backup da pasta EFI atual
3. Substituir OpenCore.efi e BOOTx64.efi
4. Substituir drivers em `EFI/OC/Drivers/`
5. Substituir todos os kexts em `EFI/OC/Kexts/`
6. Ajustar config.plist com ProperTree
7. Usar OC Snapshot (Cmd+R no ProperTree)
8. Salvar e validar config.plist

### Instalação do Sonoma
1. Baixar macOS Sonoma da App Store
2. Criar instalador USB (ou atualizar diretamente)
3. Reiniciar e selecionar instalador
4. Seguir processo normal de instalação

## ⚠️ Problemas Conhecidos e Soluções

### iGPU não funciona
- Verificar device-id: `3E9B0000`
- Confirmar SMBIOS: iMac20,1
- Boot-arg: `igfxonln=1` se necessário

### Áudio não funciona
- AppleALC atualizado
- layout-id correto no DeviceProperties
- ResetHDA se necessário

### USB não funciona
- Manter USBMap.kext atual
- Verificar XHCI Hand-off no BIOS

### Kernel Panic na inicialização
- Remover boot-arg `-v` temporariamente
- Adicionar `keepsyms=1`
- Verificar se todos os kexts estão atualizados

## 📦 Downloads Necessários

1. **OpenCore**: https://github.com/acidanthera/OpenCorePkg/releases/latest
2. **Kexts**: 
   - https://dortania.github.io/builds/ (compilações automáticas)
   - Ou repositórios individuais no GitHub
3. **ProperTree**: https://github.com/corpnewt/ProperTree
4. **GenSMBIOS**: https://github.com/corpnewt/GenSMBIOS (se precisar gerar novo serial)

## 🎯 Próximos Passos

Depois que baixar os arquivos atualizados:
1. Vou atualizar o config.plist
2. Vou documentar as mudanças específicas
3. Você substitui os arquivos binários (OpenCore.efi, drivers, kexts)
4. Usa o ProperTree para fazer OC Snapshot
5. Reinicia e testa

## 📞 Suporte

Se encontrar problemas:
- Verifique logs: `log show --predicate 'process == "kernel"' --last boot`
- OpenCore debug: adicione `Target=67` em Misc → Debug
- Comunidade: Discord Universo Hackintosh
