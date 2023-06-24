## Configure keyless SSH

- <https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server>

## Add user to sudo group

- <https://linuxize.com/post/how-to-add-user-to-sudoers-in-debian/>

```bash
usermod -aG sudo username
```

## Install Docker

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

## Packages added

```bash
sudo apt-get install \
   curl \
   git \
   postgis \
   postgresql-client \
   python3-pip \
```