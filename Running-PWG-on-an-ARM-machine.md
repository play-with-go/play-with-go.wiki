Rough notes on how to run PWG on an ARM machine:

```bash
# WIP
sudo apt-get install binfmt-support qemu-user-static
update-binfmts --display
docker run --privileged --rm tonistiigi/binfmt --install all
```