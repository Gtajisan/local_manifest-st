# Local Manifests for Xiaomi Stone (`sunstone` / `moonstone`)

Hosted under `Gtajisan` GitHub with `17` kernel (`5.4.305`) and `16.2` dependencies.

## Branches

- **`lunaris-16.2`** (default): Lunaris-AOSP 16.2 bringup (`device_xiaomi_stone` `lunaris-16.2`, `kernel_xiaomi_stone` `17`, `vendor_xiaomi_stone` `16.2`, `android_hardware_xiaomi` `lineage-23.2`, `hardware_dolby` `sony-1.0`, `packages_apps_ViPER4AndroidFX` `v4a`, `prebuilts_calyx_datura` `15-qpr2`, `vendor_lineage-priv_keys` `16.2`). *(Omits `vendor/bcr` since Lunaris-AOSP includes it.)*
- **`lineage-16`**: LineageOS 16 / 16.2 setup matching Mayuresh's `lineage-16` manifest with `17` kernel (`device_xiaomi_stone` `lineage-23.2`, `hardware_dolby` `sony-A17`, `packages_apps_DolbyUI` `a`, `vendor_bcr` `main`, plus the `16.2` trees).
- **`16.2`**: Mayuresh `16.2` device tree (`mayuresh-16.2`) with `17` kernel and `16.2` dependencies.

## Usage

```bash
git clone https://github.com/Gtajisan/local_manifest-st.git -b lunaris-16.2 .repo/local_manifests
```
