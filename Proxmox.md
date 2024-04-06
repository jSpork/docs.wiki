# Installation
## Filesystem options
* ext4: Proxmox default. Solid option if you don't need software RAID or snapshots. Not a ton of bells and whistles, but simple and efficient.
* xfs: Similar features as ext4 but can handle much larger files and can be a bit more performant.
* zfs: Allows software RAID and snapshots. Takes extra resources to manage all the bells and whistles. Best option for now when software RAID is needed. A good rule of thumb is to plan for 1 GB RAM for every TB of ZFS storage. Can be harder on SSDs because of how much extra work ZFS does.
* btrfs: Allows software RAID and snapshots. Not officially supported in Proxmox yet.