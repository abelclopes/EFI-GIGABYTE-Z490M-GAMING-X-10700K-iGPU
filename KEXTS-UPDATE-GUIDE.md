# Kexts para macOS Sonoma - Lista de Downloads

## 📦 Links Diretos para Download

### Core Kexts (OBRIGATÓRIOS)

#### 1. Lilu.kext
- **Versão mínima**: 1.6.7
- **Download**: https://github.com/acidanthera/Lilu/releases/latest
- **Arquivo**: `Lilu-X.X.X-RELEASE.zip`
- Local: `EFI/OC/Kexts/Lilu.kext`

#### 2. VirtualSMC.kext + Plugins
- **Versão mínima**: 1.3.2
- **Download**: https://github.com/acidanthera/VirtualSMC/releases/latest
- **Arquivo**: `VirtualSMC-X.X.X-RELEASE.zip`
- Instalar:
  - `VirtualSMC.kext` → `EFI/OC/Kexts/`
  - `SMCProcessor.kext` → `EFI/OC/Kexts/`
  - `SMCSuperIO.kext` → `EFI/OC/Kexts/`

#### 3. WhateverGreen.kext
- **Versão mínima**: 1.6.6
- **Download**: https://github.com/acidanthera/WhateverGreen/releases/latest
- **Arquivo**: `WhateverGreen-X.X.X-RELEASE.zip`
- Local: `EFI/OC/Kexts/WhateverGreen.kext`

#### 4. AppleALC.kext
- **Versão mínima**: 1.8.8
- **Download**: https://github.com/acidanthera/AppleALC/releases/latest
- **Arquivo**: `AppleALC-X.X.X-RELEASE.zip`
- Local: `EFI/OC/Kexts/AppleALC.kext`

#### 5. IntelMausi.kext
- **Versão atual**: 1.0.7 (já compatível)
- **Download**: https://github.com/acidanthera/IntelMausi/releases/latest
- **Arquivo**: `IntelMausi-X.X.X-RELEASE.zip`
- Local: `EFI/OC/Kexts/IntelMausi.kext`

### Manter (Não Alterar)

#### USBMap.kext
- ⚠️ **NÃO SUBSTITUIR** - É específico do seu sistema
- Local: `EFI/OC/Kexts/USBMap.kext`

## 🔄 Ordem de Instalação

1. **Backup atual**:
   ```bash
   cp -r EFI/OC/Kexts EFI/OC/Kexts.backup
   ```

2. **Remova kexts antigos** (menos USBMap.kext):
   ```bash
   # Na pasta EFI/OC/Kexts/, delete:
   - Lilu.kext
   - VirtualSMC.kext
   - SMCProcessor.kext
   - SMCSuperIO.kext
   - WhateverGreen.kext
   - AppleALC.kext
   - IntelMausi.kext
   ```

3. **Extraia e copie kexts novos**:
   - Extraia cada arquivo .zip baixado
   - Copie os .kext para `EFI/OC/Kexts/`

4. **Estrutura final** deve ser:
   ```
   EFI/OC/Kexts/
   ├── AppleALC.kext/
   ├── IntelMausi.kext/
   ├── Lilu.kext/
   ├── SMCProcessor.kext/
   ├── SMCSuperIO.kext/
   ├── USBMap.kext/          ← NÃO SUBSTITUIR
   ├── VirtualSMC.kext/
   └── WhateverGreen.kext/
   ```

## 🛠️ Atualizar Config.plist

Depois de copiar os kexts, **OBRIGATÓRIO**:

1. Abra `config.plist` com ProperTree
2. Pressione `Cmd+R` (ou `Ctrl+R` no Windows/Linux)
3. Selecione a pasta `EFI/OC/`
4. ProperTree vai fazer o "OC Snapshot" automaticamente
5. Salve o arquivo (`Cmd+S` ou `Ctrl+S`)

Isso vai:
- Atualizar a lista de kexts no config.plist
- Corrigir caminhos
- Garantir ordem correta de carregamento

## ✅ Verificação

Após atualizar, verifique no `config.plist`:

```xml
<key>Kernel</key>
<dict>
    <key>Add</key>
    <array>
        <!-- Deve ter 8 kexts listados -->
        <!-- Ordem: Lilu primeiro, depois outros -->
    </array>
</dict>
```

## 📋 Checklist

- [ ] Backup da pasta Kexts atual
- [ ] Download de todos os kexts (exceto USBMap)
- [ ] Remoção dos kexts antigos
- [ ] Cópia dos kexts novos
- [ ] OC Snapshot com ProperTree (Cmd+R)
- [ ] Salvar config.plist
- [ ] Verificar estrutura de pastas
- [ ] Testar boot (recomendado: USB primeiro)

## 🔗 Download Rápido Alternativo

Dortania build repo (builds automáticos diários):
https://dortania.github.io/builds/

Selecione "RELEASE" para cada kext necessário.

## ⚠️ Importante

- Sempre baixe versões **RELEASE**, não DEBUG
- Ordem no config.plist importa: Lilu sempre primeiro
- USBMap.kext é único para seu sistema
- Depois de atualizar kexts, sempre rode OC Snapshot
