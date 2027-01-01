<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

# YouNiXNU SM8475 Common (`sm8475_common`)

Shared Qualcomm SM8475 (Snapdragon 8+ Gen 1 / Cape) SoC configuration, drivers, and patches for [YouNiXNU](https://github.com/YouNiXNU/manifest), mounted at `hardware/qcom/sm8475/`.

## Contents

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC metadata and hardware source reference (`schema_version = 2`) |
| `configs/sm8475.config` | Shared SM8475 Kconfig fragment (`ArmCpu`, `ArmDTPlatform`, native arch timer) |
| `dts/sm8475.dtsi` | Shared SM8475 base device tree include |
| `drivers/PongWifi` | SM8475 QCA6490 / WCN6855 PCIe WiFi + `ath11k` integration (no firmware blobs) |
| `drivers/PongBaseband` | SM8475 modem / QRTR / IPA 5.1 integration (no firmware blobs) |
| `drivers/PongAdreno` | SM8475 Adreno 730 GPU / GMU / SMMU / DCVS |
| `drivers/PongNpu` | SM8475 Hexagon v69 CDSP / FastRPC |
| `drivers/PongUsb` | SM8475 DWC3 / UCSI / PD |
| `drivers/PongVideo` | SM8475 Iris 2 (VPU20) platform integration |
| `patches/drivers/QcomIris/` | Declarative CoW patch adding Iris 2 (`vpu20`) support to upstream `UniXNU/QcomIris` (`3944d59`) |
| `patches/xnu-12377/` | SoC-scoped XNU patch series (`series`, `sheng-platform-power.patch`, `native-smp-secondary.patch`) |

## License

BSD-2-Clause-Patent (aligned with `YouNiXNU/device_xiaomi_sheng`). See [LICENSE](LICENSE). Imported DTS, drivers, and patch files preserve their original licenses and authorship notices.
