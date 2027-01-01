<!-- SPDX-License-Identifier: BSD-2-Clause-Patent -->
<!-- Copyright (C) 2026 The YouNiXNU Project -->

# YouNiXNU SM8475 Common (`sm8475_common`)

Shared Qualcomm SM8475 (Snapdragon 8+ Gen 1 / Cape) SoC configuration for [YouNiXNU](https://github.com/YouNiXNU/manifest), mounted at `hardware/qcom/sm8475/`.

## Contents

| Path | Contents |
| --- | --- |
| `soc.toml` | SoC metadata and hardware source reference (`schema_version = 2`) |
| `configs/sm8475.config` | Shared SM8475 Kconfig fragment (`ArmCpu`, `ArmDTPlatform`, native arch timer) |
| `dts/sm8475.dtsi` | Shared SM8475 base device tree include |
| `patches/xnu-12377/` | SoC-scoped XNU patch series (`series`, `sheng-platform-power.patch`, `native-smp-secondary.patch`) |

## Usage

Add `sm8475_common` to `.repo/local_manifests/` at `hardware/qcom/sm8475` (see [`device_nothing_pong`](https://github.com/YouNiXNU/device_nothing_pong)) or clone directly:

```sh
git clone https://github.com/YouNiXNU/sm8475_common.git hardware/qcom/sm8475
```

## License

BSD-2-Clause-Patent. See [LICENSE](LICENSE). Imported DTS/patch files keep their original licenses and authorship notices.
