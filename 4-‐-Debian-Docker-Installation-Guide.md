# **Docker Installation – Debian 13**

## **1. Update Debian**

```
sudo apt update && sudo apt upgrade -y
```

## **2. Install prerequisites**

```
sudo apt install ca-certificates curl -y
```

## **3. Create APT keyring directory**

```
sudo install -m 0755 -d /etc/apt/keyrings
```

## **4. Download Docker GPG key**

```
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
```

## **5. Set key permissions**

```
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

## **6. Add Docker repository**

```
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/debian
Suites: $(. /etc/os-release && echo "$VERSION_CODENAME")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF
```

## **7. Update package index**

```
sudo apt update
```

## **8. Install Docker**

```
sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin -y
```

## **9. Enable Docker**

```
sudo systemctl enable --now docker
```

## **10. Verify installation**

```
sudo docker run hello-world
```

## **11. Allow Docker without sudo (Optional)**

```
sudo groupadd -f docker
sudo usermod -aG docker "$USER"
```

Log out and back in for the group change to take effect.

Test:

```
docker run hello-world
```

## **12. Verify Docker Compose**

```
docker compose version
```

Docker installation complete.