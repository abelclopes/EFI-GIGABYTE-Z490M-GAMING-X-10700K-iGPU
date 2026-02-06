# AMD Radeon RX 6600 - Configuração

## Hardware
- **GPU**: AMD Radeon RX 6600 (Navi 23)
- **Arquitetura**: RDNA 2
- **VRAM**: 8GB GDDR6

## ✅ Compatibilidade com macOS

A RX 6600 é **nativamente suportada** no macOS desde:
- **macOS Big Sur 11.4+**
- **macOS Monterey** (todas as versões)
- **macOS Ventura** (todas as versões)
- **macOS Sonoma** (todas as versões)

## 🔧 Configurações Aplicadas

### 1. iGPU em Modo Headless

A Intel UHD 630 foi configurada para modo "headless" (sem displays):

```xml
<key>AAPL,ig-platform-id</key>
<data>AwCbPg==</data>  <!-- 0x3E9B0003 - headless mode -->
```

**Vantagens**:
- iGPU disponível para encoding/decoding de vídeo (QuickSync)
- RX 6600 é o display principal
- Melhor compatibilidade com aplicativos que usam hardware acceleration

### 2. Boot-args para AMD

```
agdpmod=pikera
```

**O que faz**:
- Corrige problemas de tela preta em GPUs AMD Navi (RX 5000/6000/7000)
- Essencial para RX 6600 funcionar corretamente

### 3. Disable External GPU = FALSE

```xml
<key>disable-external-gpu</key>
<data>AAAAAA==</data>  <!-- FALSE -->
```

Permite que a RX 6600 seja reconhecida e usada.

## 🎯 O Que Funciona

✅ **Hardware Acceleration**
- Metal
- OpenCL
- H.264/HEVC encoding/decoding (via QuickSync da iGPU)

✅ **Displays**
- HDMI 2.1
- DisplayPort 1.4a
- Suporta múltiplos monitores

✅ **DRM (Netflix, Apple TV+, etc)**
- DRM funciona nativamente com RX 6600

✅ **Aplicativos**
- Final Cut Pro
- DaVinci Resolve
- Adobe Creative Suite
- Jogos via CrossOver/Wine

## ⚠️ Configurações no BIOS

Certifique-se de que no BIOS:

1. **Initial Display Output**: PCIe (não IGFX)
2. **iGPU Multi-Monitor**: Enabled (para manter QuickSync)
3. **Above 4G Decoding**: Enabled
4. **Resizable BAR**: Disabled (recomendado para Hackintosh)

## 🔍 Verificação

Após o boot, verifique se a RX 6600 está ativa:

### Terminal
```bash
system_profiler SPDisplaysDataType
```

Deve mostrar:
```
AMD Radeon RX 6600:
  Chipset Model: AMD Radeon RX 6600
  Type: GPU
  Bus: PCIe
  VRAM (Total): 8 GB
```

### Hackintool
- Abra Hackintool
- Aba "System" → verifique se mostra RX 6600
- Aba "Displays" → confirme conexões ativas

## 📊 Performance

Com a RX 6600, você terá:
- Melhor performance gráfica vs iGPU UHD 630
- Suporte para monitores 4K@120Hz
- Hardware acceleration em todos os apps
- Gaming casual funcionando bem

## 🚨 Troubleshooting

### Tela preta no boot
- Adicione `-igfxvesa` aos boot-args temporariamente
- Verifique se cabo está conectado na RX 6600 (não na motherboard)

### GPU não aparece no Sistema
- Confirme boot-arg `agdpmod=pikera`
- Verifique se GPU está firmemente conectada ao slot PCIe
- Teste em outro slot PCIe se disponível

### QuickSync não funciona
- Certifique-se que iGPU está em modo headless (`0x3E9B0003`)
- No BIOS, ative "iGPU Multi-Monitor"
- Reinicie após mudanças

## 📝 Notas

- **Não é necessário** kext adicional para RX 6600
- **WhateverGreen.kext** já fornece suporte completo
- **Drivers nativos do macOS** funcionam perfeitamente
- Desempenho é comparável ao macOS real com mesma GPU

## 🔄 Reverter para iGPU

Se precisar voltar para iGPU:

1. Mude `AAPL,ig-platform-id` para `BwCbPg==` (0x3E9B0007)
2. Mude `disable-external-gpu` para `AQAAAA==` (TRUE)
3. Remova `agdpmod=pikera` dos boot-args
4. No BIOS: Initial Display Output = IGFX

## 📚 Referências

- [WhateverGreen Documentation](https://github.com/acidanthera/WhateverGreen)
- [GPU Buyers Guide - Navi](https://dortania.github.io/GPU-Buyers-Guide/modern-gpus/amd-gpu.html#navi-10-and-20-series)
- [OpenCore Install Guide - AMD GPUs](https://dortania.github.io/OpenCore-Install-Guide/prerequisites.html#amd-gpu-support)
