## 1 - Partitionning

uefi-gpt layout (the order is random);
    
    boot part;	/boot			fat32		1gb
    RAM part;	[swap]			swap(w mkswap)	4-10gb
    home part; 	/home			ext4		user files
    root part;	/			ext4		systemfiles (packages, etc..)

### partition creation;

#### if you want a dualboot windows

install windows firstly
    let at least 40 Gb for arch
    select GPT partition scheme for UEFI systems for your windows files
    disable secure boot and boot into your arch linux live iso

create gpt disklabel part

    $ fdisk /dev/sda
    $ g
    $ n
    
part number default (ENTER)
first sector default (ENTER)
    
create a partition of 2 GiB

    $ +2G
    
repeat for the other partitions (change size)

### partition formating;

create a fat32 partition on sda1
	
    $ mkfs.fat -F 32 /dev/sda1

create a swap partition on sda2

	$ mkswap /dev/sda2

create a etx4 partition on sda3

	$ mkfs.ext4 /dev/sda3

etc..

	partition mounting;

thing to know
    always mount the / (root) partition first, then the other (required for genfstab)

create mountpoint / + mount /dev/sdaX on it
	
    $ mount /dev/sdaX /mnt

create the mountpoint file 'mnt/boot' + mount the boot partition on it

	$ mount --mkdir /dev/sdaX /mnt/boot

enable the swap volume with swapon

	$ swapon /dev/sdaX

create the mountpoint file 'mnt/home' + mount the boot partition on it

	$ mount --mkdir /dev/sdaX /mnt/home


