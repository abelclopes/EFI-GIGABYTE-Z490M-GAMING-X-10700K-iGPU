# macOS Sequoia (15.x) - Guia de Instalação

## ✅ Compatibilidade Confirmada

Seu hardware é **totalmente compatível** com o macOS Sequoia:

| Componente | Modelo | Status |
|------------|--------|--------|
| **CPU** | Intel i7-10700K (Comet Lake) | ✅ Suportado |
| **GPU** | AMD Radeon RX 6600 (Navi 23) | ✅ Nativo |
| **iGPU** | Intel UHD 630 (Headless) | ✅ QuickSync |
| **Ethernet** | Intel I219-V | ✅ Suportado |
| **Audio** | Realtek ALC1200 | ✅ Suportado |
| **Chipset** | Intel Z490 | ✅ Suportado |
| **SMBIOS** | iMac20,1 | ✅ Compatível |

## 📦 Versões Atuais

- **OpenCore**: 1.0.6
- **Lilu**: 1.7.1
- **WhateverGreen**: 1.7.0
- **AppleALC**: 1.9.6
- **VirtualSMC**: 1.3.7
- **IntelMausi**: 1.0.8

Todas as versões são compatíveis com Sequoia!

## 🚀 Preparação

### 1. Backup Completo
- Faça backup do macOS atual (Time Machine)
- Faça backup da EFI atual (já está em git)
- Faça backup de dados importantes

### 2. Verificar BIOS

Confirme estas configurações no BIOS:

```
CFG Lock: Disabled
VT-d: Disabled (ou usar DisableIoMapper)
VT-x: Enabled
Above 4G Decoding: Enabled
Resizable BAR: Disabled
XHCI Hand-off: Enabled
CSM: Disabled
Secure Boot: Disabled

Initial Display Output: PCIe (para RX 6600)
iGPU Multi-Monitor: Enabled
```

### 3. Configuração Atual da EFI

Já está tudo pronto:

✅ **iGPU em Modo Headless**
- AAPL,ig-platform-id: `0x3E9B0003`
- QuickSync habilitado
- Não exibe imagem

✅ **RX 6600 como GPU Principal**
- Suporte nativo no Sequoia
- Boot-arg: `agdpmod=pikera`
- Metal 3 suportado

✅ **Boot-args Configurados**
```
-v keepsyms=1 agdpmod=pikera
```

## 📥 Baixar macOS Sequoia

### Opção 1: Da App Store (Recomendado)
1. Abra a App Store
2. Pesquise "macOS Sequoia"
3. Clique em "Obter" ou "Download"

### Opção 2: gibMacOS (Linux/Windows)
```bash
git clone https://github.com/corpnewt/gibMacOS
cd gibMacOS
python3 gibMacOS.command
# Selecione macOS Sequoia
```

### Opção 3: macrecovery.py (OpenCore)
```bash
cd OpenCore-1.0.6/Utilities/macrecovery
python3 macrecovery.py -b Mac-CFF7D910A743CAAF -m 00000000000000000 download
```

## 💿 Criar Instalador USB (Opcional)

### No macOS:
```bash
# Formatar USB como Mac OS Extended (Journaled), GUID
sudo /Applications/Install\ macOS\ Sequoia.app/Contents/Resources/createinstallmedia --volume /Volumes/MyVolume
```

### Copiar EFI para USB:
```bash
# Montar EFI do USB
sudo diskutil mount /dev/disk2s1

# Copiar EFI
cp -r /caminho/para/EFI /Volumes/EFI/
```

## 🔧 Instalação

### Método 1: Atualização Direta (Se já tem macOS)

1. **Backup completo**
2. **Baixe Sequoia da App Store**
3. **Monte a EFI do seu sistema**:
   ```bash
   sudo diskutil mount /dev/disk0s1
   ```
4. **Substitua a EFI antiga pela nova** (deste repositório)
5. **Reinicie e execute o instalador do Sequoia**

### Método 2: Instalação Limpa (USB)

1. **Crie USB bootável** com Sequoia
2. **Copie EFI para o USB**
3. **Boot pelo USB** (F12 no boot)
4. **Selecione "Install macOS Sequoia"**
5. **Siga o assistente de instalação**

## 🎯 Primeira Inicialização

Após instalar:

1. **Configure o sistema** (região, usuário, etc)
2. **Copie EFI para o disco interno**:
   ```bash
   sudo diskutil mount /dev/disk0s1
   cp -r /Volumes/EFI-USB/EFI /Volumes/EFI/
   ```
3. **Reinicie sem USB**

## ✅ Verificações Pós-Instalação

### 1. GPU
```bash
system_profiler SPDisplaysDataType
```
Deve mostrar **AMD Radeon RX 6600** com 8 GB VRAM

### 2. Áudio
- Teste saída de som
- Teste entrada de microfone

### 3. Ethernet
```bash
ifconfig en0
```
Deve mostrar interface ativa

### 4. iMessage/FaceTime
- Abra Preferências → Apple ID
- Faça login
- Teste iMessage e FaceTime

### 5. QuickSync (iGPU)
- Exporte vídeo no Final Cut Pro
- Deve usar hardware acceleration

## 🔍 Novidades do Sequoia

### Recursos Funcionais
✅ **Metal 3** - RX 6600 suportada
✅ **Continuity Camera** - Com iPhone
✅ **Stage Manager** - Gerenciamento de janelas
✅ **Freeform** - App de colaboração
✅ **System Settings** - Nova interface
✅ **Passkeys** - Autenticação moderna

### Recursos Não Funcionais (Limitações de Hackintosh)
❌ **Apple Intelligence** - Requer chip Apple Silicon
❌ **iPhone Mirroring completo** - Funcionalidade limitada
❌ **Continuity Camera** avançado - Recursos parciais

## 🚨 Troubleshooting

### Tela Preta no Boot
1. Adicione `-igfxvesa` aos boot-args temporariamente
2. Verifique se monitor está na RX 6600 (não motherboard)
3. Confirme `agdpmod=pikera` está nos boot-args

### Kernel Panic
1. Boot com `-v debug=0x100 keepsyms=1`
2. Tire foto do panic
3. Verifique se todos os kexts estão atualizados

### GPU não reconhecida
1. Verifique RX 6600 está firmemente conectada
2. Confirme `agdpmod=pikera` nos boot-args
3. Teste em outro slot PCIe

### Áudio não funciona
1. Verifique `layout-id` no DeviceProperties (atual: 50)
2. Teste outros layouts: 1, 7, 11
3. Confirme AppleALC está carregando

### Ethernet não funciona
1. IntelMausi deve estar na versão 1.0.8
2. Reinstale do zero se necessário

### iMessage/FaceTime não funciona
1. Gere novos seriais com GenSMBIOS
2. Use SMBIOS iMac20,1
3. Limpe NVRAM e tente novamente

## 📊 Performance Esperada

Com seu hardware no Sequoia:

- **Geekbench 5**: ~1300 single / ~8500 multi-core
- **Cinebench R23**: ~9500 multi-core
- **Metal Score**: ~60000+ (RX 6600)
- **Gaming**: 1080p médio-alto em jogos suportados
- **Edição de Vídeo**: 4K@60fps suave com QuickSync

## 🔄 Manutenção

### Atualizar para versões futuras do Sequoia
1. Sempre faça backup antes
2. Atualize normalmente via System Settings
3. EFI deve continuar funcionando

### Atualizar OpenCore
1. Faça backup da EFI atual
2. Baixe versão mais recente
3. Substitua apenas OpenCore.efi, BOOTx64.efi, OpenRuntime.efi
4. Use ProperTree para fazer OC Snapshot

### Atualizar Kexts
1. Use [Kext Updater](https://www.sl-soft.com/kext-updater/)
2. Ou baixe manualmente de [Dortania Builds](https://dortania.github.io/builds/)
3. Sempre faça backup antes

## 📚 Recursos Úteis

- **OpenCore Guide**: https://dortania.github.io/OpenCore-Install-Guide/
- **Sequoia Compatibility**: https://dortania.github.io/OpenCore-Install-Guide/macos-limits.html
- **AMD GPU Guide**: https://dortania.github.io/GPU-Buyers-Guide/
- **Comet Lake Guide**: https://dortania.github.io/OpenCore-Install-Guide/config.plist/comet-lake.html

## 🎉 Pronto!

Sua EFI está **100% pronta para o macOS Sequoia**!

**Checklist Final**:
- ✅ OpenCore 1.0.6
- ✅ Kexts atualizados
- ✅ RX 6600 configurada
- ✅ iGPU em headless mode
- ✅ Boot-args corretos
- ✅ BIOS configurado
- ✅ Backup realizado

**Boa instalação!** 🚀
