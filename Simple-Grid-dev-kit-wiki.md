# Welcome to the simple_grid_puppet_dev_kit wiki!

## Using vscode for remote editing:


On server machine:
[Follow this instructions to install and export directory (NFS)](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/6/html/storage_administration_guide/ch-nfs)

On client machine:

**MacOS**
```
sudo mount -t nfs -o  resvport,rw <server_machine>:<exported_dir> <local_dir>

sudo /Applications/Visual\ Studio\ Code.app/Contents/MacOS/Electron &
```