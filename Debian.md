Quick configuration of Debian Bookworm (12)

## SSH

### Generate SSH key

- <https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent>
- <https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account>

### Configure keyless SSH

- <https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server>

## Add user to sudo group

- <https://linuxize.com/post/how-to-add-user-to-sudoers-in-debian/>

```bash
usermod -aG sudo username
```

## Install Docker

- <https://docs.docker.com/engine/install/debian/>
- <https://docs.docker.com/engine/install/linux-postinstall/>
- <https://docs.docker.com/engine/install/debian/#set-up-the-repository>

## Install Rust

- <https://rustup.rs/>

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

## Fix Poetry Keyring issue

- <https://github.com/python-poetry/poetry/issues/6354>
- <https://github.com/python-poetry/poetry/issues/6668>

```bash
export PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring
```

## Extra Packages

### Debian Packages added

```bash
sudo apt-get install -y \
   bat \
   curl \
   gdal-bin \
   git \
   git-extras \
   libssl-dev \
   lsd \
   neovim \
   osm2pgrouting \
   osm2pgsql \
   osmctools \
   osmium-tool \
   pkg-config \
   postgis \
   postgresql-client \
   python3-pip \
   python3-poetry
```

### Unpackaged Rust tools

- [Bottom](https://github.com/ClementTsang/bottom)
- [Dust](https://github.com/bootandy/dust)
- [MDCat](https://github.com/swsnr/mdcat)
- [Starship](https://starship.rs/)
- [Zeillij](https://github.com/zellij-org/zellij)