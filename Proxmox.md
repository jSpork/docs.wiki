# Installation
## Filesystem options
* ext4: Solid option if you don't need software RAID or snapshots. Not a ton of bells and whistles, but simple and efficient.
* xfs: Similar features as ext4 but can handle much larger files and can be a bit more performant.
* zfs: Allows software RAID and snapshots. Takes extra resources to manage all the bells and whistles. Best option for now when software RAID is needed.
* btrfs: Allows software RAID and snapshots. Not officially supported in Proxmox yet.